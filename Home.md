# AstroLumina ArgoCD Wiki

GitOps bootstrap for the AstroLumina platform on RKE2: a complete ArgoCD install plus the wiring that syncs the [AstroLumina-Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) and [AstroLumina-Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm) repos into the cluster — all with **manual** sync (nothing auto-applies).

Core principle: **git is the single source of truth; ArgoCD makes the cluster match it.** ArgoCD continuously watches the repos and the cluster; a git commit becomes the deployment action, drift becomes visible (`OutOfSync`), and rollback is `git revert` — not archaeology.

```mermaid
flowchart LR
    DEV["Operator commits manifests<br/>(K8s / Helm repos)"] --> GIT["GitHub (source of truth)"]
    GIT -->|"watch"| AC["ArgoCD control plane<br/>(namespace argocd)"]
    AC -->|"kustomize build /<br/>helm template"| DIFF["Diff vs cluster state"]
    AC -->|"manual SYNC per app<br/>(PRUNE ticked)"| K8S["RKE2 cluster<br/>astrolumina-development / -staging / -production"]
    K8S -->|"health + sync status back"| UI["ArgoCD UI<br/>(argocd.k8s.astrolumina.ro)"]
```

## Pages

| Page | Purpose |
|---|---|
| [Bootstrap](Bootstrap) | Full install order: ArgoCD itself, Doppler operator, `ghcr-secret`, AppSets, first SYNC |
| [Guide](Guide) | Prerequisites, ArgoCD concepts, installation rationale, repo wiring, and day-2 operations |

## Layout

- `install/` — namespace + explicit cluster-admin grant for the ArgoCD service accounts (applied once before the Helm release), plus the admin-password script (run once right after the Helm release).
- `apps/` — two ApplicationSets (one per source repo), each stamping three per-environment Applications (`development`, `staging`, `production`), all with manual sync:
  - `apps/astrolumina-kubernetes.yaml` — Kustomize env directories from the Kubernetes repo (staging/production carry blue + green Deployments; a live flip is a git commit changing the `53-live-services.yaml` selectors, then SYNC).
  - `apps/astrolumina-helm.yaml` — Helm releases (`helm template` with `values.yaml` + the env values file; blue/green via per-service `blueGreen.liveColors` and `imageTags` in the values file).
- [Guide](Guide) — the theory, install and day-2 guide (see especially its **§0 prerequisites** before any first SYNC).

## What ArgoCD is (and is not)

Good for: owning the deploy step end-to-end (commit → sync); blue/green discipline (both colors visible with health and which Service is live); day-2 visibility (which commit is live where, what drifted). Not for: building images or running tests (that is CI — CD only), managing secret content (values still come from the [Doppler operator](Bootstrap), ArgoCD just applies the `DopplerSecret` CRs), or emergency surgery (`kubectl` directly, reconcile git afterwards).

## Day-2 cheat-sheet

```bash
# Sync status of everything
ssh "$K8S_CP_CONN" -- "kubectl get applications -n argocd"

# Full detail on one app (health, sync state, live commit SHA)
ssh "$K8S_CP_CONN" -- "kubectl describe application astrolumina-production -n argocd"

# Rollback = move targetRevision to the previous tag (or git revert), ArgoCD re-syncs
# Temporarily stop ArgoCD from touching an app: UI → app Details → SYNC POLICY → disable Auto-Sync
```

Note: `selfHeal` only acts under **automated** sync — with manual sync it is inert, so don't expect automatic drift correction in the current all-manual setup.
