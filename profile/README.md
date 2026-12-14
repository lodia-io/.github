<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="lodia-logo-white.svg">
    <img src="lodia-logo.svg" width="140" alt="Lodia">
  </picture>
</p>

Lodia runs Kubernetes control planes as pods on one management cluster, and worker nodes anywhere join them with `kubeadm`.
You describe a cluster in one object, a `ControlPlane`, and Lodia gives it an API server, a controller manager, a scheduler and an etcd of its own.

**[Documentation](https://docs.lodia.io/)** · [Get started](https://docs.lodia.io/getting-started/) · [Releases](https://github.com/lodia-io/lodia/releases)

- [lodia](https://github.com/lodia-io/lodia): the operator and its Helm chart, and [why it is built this way](https://github.com/lodia-io/lodia/tree/main/docs/decisions)
- [cluster-api-provider-lodia](https://github.com/lodia-io/cluster-api-provider-lodia): the Cluster API control plane provider
- [Contributing](https://github.com/lodia-io/lodia/blob/main/CONTRIBUTING.md), [security policy](https://github.com/lodia-io/lodia/blob/main/SECURITY.md), [code of conduct](https://github.com/lodia-io/lodia/blob/main/CODE_OF_CONDUCT.md)
- hello@lodia.io
