# Bootstrap

The exact install order. Nothing below works until the ArgoCD UI answers with your admin login. Bootstrap always uses the two-machine model: `doppler` runs on your **laptop**, `kubectl` runs on the **control plane** (the connection string itself comes from Doppler):

```bash
export K8S_CP_CONN=$(doppler secrets get K8S_CP_CONN --plain --project astrolumina --config prd)
```

## Before anything: prerequisites ([Guide](Guide) §0)

ArgoCD syncs **exactly what is in git** — no selective apply. Three things must be completed in the source repos before pointing production at them:

1. **Placeholders out of `production/`** — the prod kustomization must no longer list `01-ghcr-secret.yaml` / `02-secrets.yaml`; a first sync would overwrite the live secrets with placeholders. Verify: `grep -n "01-\|02-" production/kustomization.yaml` returns nothing.
2. **Production images pinned in git** — prod manifests declare the exact pinned tags (e.g. at the time of the guide: frontend `2.0.7`, astrology `2.0.7`, booking `2.0.6`, payment `2.0.7`). Once ArgoCD owns the namespace, an image upgrade is a commit changing a tag and rollback is `git revert` — stop running `kubectl set image` by hand.
3. **Everything committed and pushed** — `git status` clean; ArgoCD reads the remote, not your laptop.

Also required before the first SYNC: the Traefik CRDs on staging/production (`IngressRoute`, `Middleware` — shipped with RKE2), and the `ghcr-secret` image-pull secret (step 5 below).

## 1. Install ArgoCD (Helm chart `argo/argo-cd`)

```bash
# Fresh VM: expose RKE2's kubectl once per control plane
ssh "$K8S_CP_CONN" -- "sudo ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl && mkdir -p ~/.kube && sudo cat /etc/rancher/rke2/rke2.yaml > ~/.kube/config && chmod 600 ~/.kube/config && kubectl get nodes"

# Namespace + explicit cluster-admin grant (from this repo root)
kubectl apply -k install/

# Helm CLI once per CP (RKE2 ships the controller, not the CLI)
ssh "$K8S_CP_CONN" -- "helm version >/dev/null 2>&1 || curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash"
ssh "$K8S_CP_CONN" -- "helm repo add argo https://argoproj.github.io/argo-helm 2>/dev/null || true; helm repo update"

# Newest chart version, resolved automatically
CHART_VERSION=$(ssh "$K8S_CP_CONN" -- "helm show chart argo/argo-cd | grep '^version:' | awk '{print \$2}'")
echo "Installing argo-cd chart version: ${CHART_VERSION}"
```

Values (`~/argocd-values.yaml` on the CP): `server.ingress.enabled: false` (a Traefik `IngressRoute` replaces the chart Ingress) and `server.extraArgs: ["--insecure"]` (Traefik terminates TLS at the edge, so the server must serve plain HTTP or the UI route 502s):

```bash
cat <<'EOF' | ssh "$K8S_CP_CONN" -- "cat > ~/argocd-values.yaml"
server:
  ingress:
    enabled: false
  extraArgs:
    - --insecure
EOF

ssh "$K8S_CP_CONN" -- "helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace --version ${CHART_VERSION} -f ~/argocd-values.yaml"
ssh "$K8S_CP_CONN" -- "kubectl rollout status deploy/argocd-server -n argocd --timeout=300s"
```

### Admin password (script, once right after the Helm release)

```bash
export K8S_CP_CONN=$(doppler secrets get K8S_CP_CONN --plain --project astrolumina --config prd)
./install/set-argocd-admin-password.sh
```

The script reads the pre-hashed bcrypt value `ARGOCD_ADMIN_PASSWORD_HASH` (preferred) or `ARGOCD_ADMIN_PASSWORD` from Doppler (`astrolumina`/`prd`), patches only the password keys of `argocd-secret`, deletes the initial-password secret, and restarts the server. Generate the hash with `htpasswd -nbB admin` and store it in Doppler; re-run the script for rotation. Fallback without the script: read `argocd-initial-admin-secret -n argocd`, user `admin`.

### Expose the UI (HTTPS-only via Traefik)

```bash
cat <<'EOF' | ssh "$K8S_CP_CONN" -- "kubectl apply -f -"
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: argocd-server
  namespace: argocd
  annotations:
    kubernetes.io/ingress.class: traefik
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`argocd.k8s.astrolumina.ro`)
      kind: Rule
      services:
        - name: argocd-server
          port: 80
  tls: {}
EOF
```

Laptop `/etc/hosts`: `192.168.122.11 argocd.k8s.astrolumina.ro`, then open `https://argocd.k8s.astrolumina.ro/` (lab default cert). No Traefik basicAuth in front — ArgoCD's own login is the gate (same as Grafana, unlike Prometheus).

## 2. Install the Doppler operator (once per cluster rebuild, before any SYNC)

Every Application syncs `DopplerSecret` CRs, and every Deployment mounts its env from the Doppler-managed Secrets via `secretKeyRef` — no ConfigMaps. Without the operator, synced `DopplerSecret` objects resolve to nothing and every pod fails at startup (Zod validation, exit 1).

```bash
ssh "$K8S_CP_CONN" -- "kubectl apply -f https://github.com/DopplerHQ/kubernetes-operator/releases/latest/download/recommended.yaml"
```

The operator authenticates per environment with a token Secret created **imperatively** (never in git), one per Doppler config: `doppler-token-dev`, `doppler-token-stg`, `doppler-token-prd` — all in the `doppler-operator-system` namespace. Each is created from the `DOPPLER_SERVICE_TOKEN` Doppler secret, e.g. for development:

```bash
export DOPPLER_SERVICE_TOKEN=$(doppler secrets get DOPPLER_SERVICE_TOKEN --plain --project astrolumina --config dev)
ssh "$K8S_CP_CONN" -- 'kubectl create secret generic doppler-token-dev -n doppler-operator-system --from-literal=serviceToken='"$DOPPLER_SERVICE_TOKEN"' --dry-run=client -o yaml | kubectl apply -f -'
```

Repeat with `--config stg` / `--config prd`. Each config populates the four `env-*` Secrets (`env-frontend-secrets`, `env-astrology-api-secrets`, `env-booking-api-secrets`, `env-payment-api-secrets`) in `astrolumina-<environment>`; verify before touching ArgoCD:

```bash
ssh "$K8S_CP_CONN" -- "kubectl get secrets -n astrolumina-development | grep '^env-'"
```

Re-applying is a no-op on secrets, so ArgoCD can sync the `DopplerSecret` CRs freely without ever overwriting values, and the Deployments carry the `secrets.doppler.com/reload` annotation so pods restart whenever a synced value changes. If a pod still fails at startup after SYNC, the fix is "add the missing key in Doppler".

## 3. Create the image-pull secret (`ghcr-secret`) in all three namespaces

App images live in the **private** GHCR and every Deployment declares `imagePullSecrets: [{name: ghcr-secret}]`. Without this Secret every pod stays `ImagePullBackOff` / `ErrImagePull` forever while ArgoCD shows the apps synced — the classic "deployed but dead" fresh cluster. Rules:

- GitHub tokens must never enter git — the Secret is created imperatively; `01-ghcr-secret.yaml` placeholders must stay out of the live kustomizations (§0).
- Kubernetes Secrets are per-namespace: one block per environment, each using its own Doppler config.
- The token needs only the `read:packages` scope.

Full command blocks for development, staging and production (each fetching `K8S_CP_CONN`, `GITHUB_USER`, `GITHUB_TOKEN`, `GITHUB_EMAIL` from Doppler and running `kubectl create namespace` + `kubectl create secret docker-registry ghcr-secret` through SSH) are in the repository README's "GHCR image-pull secret" section — run them verbatim, then verify:

```bash
ssh "$K8S_CP_CONN" -- "kubectl get secret ghcr-secret -n astrolumina-development"
ssh "$K8S_CP_CONN" -- "kubectl get secret ghcr-secret -n astrolumina-staging"
ssh "$K8S_CP_CONN" -- "kubectl get secret ghcr-secret -n astrolumina-production"
```

If pods still report `ErrImagePull`, the token is expired or lacks `read:packages` — re-run the block with a fresh token (GitHub Settings → Developer settings → Personal access tokens, classic).

## 4. Apply the ApplicationSets and SYNC

From the repo root on the laptop (this repo is not mounted on the CP; stream the files over stdin):

```bash
ssh "$K8S_CP_CONN" -- "kubectl apply -f -" < apps/astrolumina-kubernetes.yaml
ssh "$K8S_CP_CONN" -- "kubectl apply -f -" < apps/astrolumina-helm.yaml
```

Both stamp three Applications per source repo (`astrolumina-kubernetes-{development,staging,production}` and `astrolumina-helm-{development,staging,production}`), `targetRevision: HEAD`, `CreateNamespace=true`, **manual sync** on all (no `automated` block on purpose). Open the ArgoCD UI, review the diff per app, and press **SYNC** — staging first, production last, development whenever. Tick PRUNE at sync time to delete cluster objects removed from git.

Day-2 sync discipline ([Guide](Guide) §5b): production should graduate to a pinned `targetRevision` tag instead of `HEAD`, and automated sync + `selfHeal: true` only after the manual promotion flow feels boring.
