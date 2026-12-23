# Demo gitops

Flux-managed cluster state for a Hetzner VM k3s node.

## Layout

```
clusters/hetzner-vm/     # Flux Kustomization registrations
apps/                    # one directory per application
  podinfo/               # demo app: shows the HelmRelease pattern to copy
infrastructure/          # cluster-wide things: ingress, cert-manager, operators
```

## Adding an app (the pattern)

1. `mkdir apps/<name>` containing:
   - `repository.yaml` — the Helm chart source (HelmRepository), unless already defined
   - `release.yaml` — a `HelmRelease` with `values:` overrides
   - plain manifests if the app is raw YAML instead of a chart
   - `kustomization.yaml` listing the files above
2. Reference it from `apps/kustomization.yaml`.
