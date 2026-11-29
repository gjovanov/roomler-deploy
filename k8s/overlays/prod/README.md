# roomler (old) prod overlay

ArgoCD (`roomler-old`, automated sync with prune and selfHeal) reconciles this path from `main`.
Base lives under `../../base`.

This is the **legacy** Roomler (Nuxt 2 SSR). The newer Roomler AI lives at
`roomler-ai` namespace + `roomler-ai-deploy` repo; do not confuse.

## Current state

- **Retired on 2026-11-29**: every workload at zero replicas, volumes and secrets kept. The
  top-level README's "Retired" section says what was kept and how to bring it back.
- The app's image is `registry.roomler.ai/roomler` (`images:` in `kustomization.yaml`); janus,
  redis and mongo come from Docker Hub.
- Secrets (`roomler-secret`, `mongodb-secret`) sealed under `base/sealed/`.
- PVCs managed out-of-tree.

## Deployment

A push to `main` is all it takes: ArgoCD syncs on its own. selfHeal reverts a `kubectl scale` or
`kubectl rollout restart` within seconds, so every change goes through git. A restart edits the
`kubectl.kubernetes.io/restartedAt` annotation in `base/deployment-roomler.yaml`.
