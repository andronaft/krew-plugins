# krew-plugins

A custom [Krew](https://krew.sigs.k8s.io/) index for kubectl plugins by [andronaft](https://github.com/andronaft).

| Plugin | What it does | Source |
|---|---|---|
| `guard-workloads` | Checks Kubernetes manifests, Helm charts and Kustomize overlays against your cluster and fixes the files | [k8s-guardian](https://github.com/andronaft/k8s-guardian) ([site](https://zhukovskyi.space/tools/k8s-guardian/)) |

## Install

```bash
kubectl krew index add andronaft https://github.com/andronaft/krew-plugins.git
kubectl krew install andronaft/guard-workloads
kubectl guard-workloads --help
```

The manifest in `plugins/` is copied from `docs/krew/` in the k8s-guardian repo on each release.

More about the tools: [zhukovskyi.space/tools](https://zhukovskyi.space/tools/).
