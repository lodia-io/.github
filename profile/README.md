<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="lodia-logo-white.svg">
    <img src="lodia-logo.svg" width="140" alt="Lodia">
  </picture>
</p>

Lodia is an open-source operator for hosted Kubernetes control planes.
It runs each cluster's API server, controller manager, scheduler and etcd as pods on one management cluster, from one `ControlPlane` object, and worker nodes anywhere join with `kubeadm`.
It is alpha: every release so far is a pre-release, and its API may change between two of them.

**[Documentation](https://docs.lodia.io/)** · [Get started](https://docs.lodia.io/getting-started/) · [Releases](https://github.com/lodia-io/lodia/releases)

- [lodia](https://github.com/lodia-io/lodia): the operator and its Helm chart, and [why it is built this way](https://github.com/lodia-io/lodia/tree/main/docs/decisions)
- [cluster-api-provider-lodia](https://github.com/lodia-io/cluster-api-provider-lodia): the Cluster API control plane provider
- [Contributing](https://github.com/lodia-io/lodia/blob/main/CONTRIBUTING.md), [security policy](https://github.com/lodia-io/lodia/blob/main/SECURITY.md), [code of conduct](https://github.com/lodia-io/lodia/blob/main/CODE_OF_CONDUCT.md)
- hello@lodia.io
