# Hosted Helm inventory

Install this chart on each shared hosted cluster **before deploying the project-deletion changes**. Build and publish the existing `cluster-services/agent` binary/image from the same commit; older images do not support the `helm-inventory` mode. The image value is intentionally required.

```sh
helm upgrade --install porter-helm-inventory charts/addons/porter-helm-inventory \
  --namespace porter-control-plane --create-namespace \
  --set-string image='<agent-image-built-from-this-commit>@sha256:<digest>'
```

The service is internal and reached through the Kubernetes API service proxy. Each request carries a short-lived token for the preinstalled `porter-helm-inventory-client` ServiceAccount. The service verifies the token and tenant namespace's project label before reading releases. The client account has no RBAC grants; it identifies the authorized control-plane caller, while the control-plane's own credential authenticates the API proxy request.

The inventory process needs read access to Helm Secrets across tenants. Release decoding happens inside the shared cluster; its response contains only release name, namespace, revision, status, and chart name. Configuration, default values, manifests, and decode error content are never included. Metadata is not cached. Failed reads return partial summaries with `checks_complete: false`.

Deletion checks do not install this service or create tenant resources. A confirmed missing tenant namespace is empty. A missing service, client ServiceAccount, invalid credential, or failed read makes the deletion check incomplete.

Both backend deployments must have the same `GITEA_*`, `PORTER_AWS_*`, and `AWS_ASSUME_ROLE_CHAIN_BASE64` settings used by the control plane. The legacy deletion endpoint now uses the same read-only source constructor as the blocker GET endpoint instead of seeding contracts through CCP.

Rollout order: publish the agent image, install and verify the inventory service on every hosted cluster, configure both backends, then deploy the backend feature. The original addon endpoint and addon page do not use this service.

To roll back, revert the backend feature before removing the inventory service. Keep the last working inventory image digest and chart version available until both backends are verified.
