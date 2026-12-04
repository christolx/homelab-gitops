# homelab-gitops

What runs where on the `omenmotion` k3s node. Argo CD pulls this repo; nothing
pushes to the cluster and no cluster credentials live in CI.

```
bootstrap/   argocd-values.yaml (Argo CD Helm values), root.yaml (app-of-apps)
apps/        Applications: argocd, sealed-secrets, platform, cartlabs, foodlink
platform/    cluster add-on config (sealed Argo CD notification secret)
workloads/
  cartlabs/  values.yaml (imageTag bumped by cartlabs CI), secrets/*.sealed.yaml
  foodlink/  plain manifests; image bumps are manual commits
```

## How a release flows

1. Merge to `cartlabs` `master` -> CI publishes `ghcr.io/christolx/cartlabs-*:sha-<commit>`.
2. CI `promote` job commits here: chart `targetRevision` in `apps/cartlabs.yaml`
   and `global.imageTag` in `workloads/cartlabs/values.yaml` -> same commit SHA.
3. Argo CD polls (3 min), syncs: data stores (wave -1) -> migrations (`Sync`
   hooks, wave 0) -> apps (wave 1) -> search reindex + smoke test (`PostSync`).
4. Failed smoke -> failed sync -> Discord alert.

Rollback: `git revert <promote commit>`. Drift (`kubectl edit`) is reverted by
self-heal.

Caveat: chart revision lives in the Application spec (applied by `root`) while
values are read by `cartlabs` directly, so one sync can briefly pair a new
image tag with the previous chart. The next reconcile converges; chart changes
that need the new image only risk one failed sync (alerted), not drift.

## Bootstrap (fresh cluster)

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd --version 10.20.4 \
  --namespace argocd --create-namespace -f bootstrap/argocd-values.yaml
kubectl apply -f bootstrap/root.yaml
```

Argo CD then adopts itself (`apps/argocd.yaml`) and installs everything else.
Delete the bootstrap Helm release record afterwards so only Argo owns it:

```bash
kubectl -n argocd delete secret -l owner=helm,name=argocd
```

Initial admin password: `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d`
(change it, then delete that secret).

Fresh Cartlabs install has no seed hook under Argo CD. Seed once:

```bash
kubectl -n cartlabs create job cartlabs-seed-once --from=cronjob/cartlabs-reset
```

## Secrets

Plain Secrets never enter Git. Seal on the node (controller public key):

```bash
kubectl create secret generic NAME -n NS --from-literal=KEY=VALUE \
  --dry-run=client -o yaml \
| kubeseal --format yaml > workloads/APP/secrets/NAME.sealed.yaml
```

Adopting an existing Secret: annotate it first, or the controller refuses to
overwrite it:

```bash
kubectl -n NS annotate secret NAME sealedsecrets.bitnami.com/managed=true
```

After rotating a Cartlabs secret, change `global.secretRevision` to roll pods.

**Sealing key backup.** Losing the controller key = every sealed file is junk.
Back it up off-cluster (password manager) after install and after each key
renewal (30 days):

```bash
kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key.yaml
```

Restore: apply that file before installing the controller.

## Access

`argocd.christofletjhai.dev` and `grafana.christofletjhai.dev` route
Cloudflare Tunnel -> Traefik `web` entrypoint. Cloudflare Access (owner email)
guards both; Argo CD and Grafana keep their own logins because LAN clients can
reach Traefik directly and bypass Access.

## Safety

- Applications carry no `resources-finalizer`: deleting an Application leaves
  its workloads running.
- `foodlink` Namespace and PostgreSQL StatefulSet: `Delete=false,Prune=false`.
- StatefulSet PVCs are never pruned (Kubernetes keeps volumeClaimTemplate PVCs).
- Pause reconcile before manual live changes (`make k3s-reset` does this for
  Cartlabs). Do not patch `spec.syncPolicy`: `root` owns it and reverts it.
  ```bash
  kubectl -n argocd annotate app cartlabs argocd.argoproj.io/skip-reconcile=true
  kubectl -n argocd annotate app cartlabs argocd.argoproj.io/skip-reconcile-   # resume
  ```
