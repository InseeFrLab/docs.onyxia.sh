---
description: Choose where user services run, and which Kubernetes permissions the Onyxia API gets.
icon: shield-halved
---

# Namespaces and permissions

The Onyxia API runs `helm install`, `helm upgrade` and `helm uninstall` on behalf of your users. Two choices decide what it needs on the cluster:

* **where services run**: every user in one shared namespace (single namespace), or one namespace per user and per group (multi namespace);
* **which identity the API uses** to deploy them (`authenticationMode`).

The Onyxia chart derives the RBAC of the API, and whether to deploy the onboarding, from the first region in `onyxia.api.regions`. You usually only have to set `singleNamespace`.

| Layout                     | Region configuration     | Authentication mode used                       | What the API gets                                                        |
| -------------------------- | ------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------ |
| Single namespace (default) | nothing                  | `serviceAccount`                               | `admin` in the Onyxia namespace only                                     |
| Multi namespace            | `singleNamespace: false` | `serviceAccountInTargetNamespace` (by default) | the right to impersonate one service account, nothing else on the cluster |

## Single namespace (default)

Without region, or with a region that does not set `singleNamespace`, all services are deployed in the namespace where Onyxia is installed. This suits a datalab for a single team, or a region dedicated to one project.

The chart binds the API service account to the `admin` ClusterRole with a `RoleBinding` in the release namespace. Nothing is created at the cluster level, so you can install Onyxia without cluster-admin rights.

{% code title="apps/onyxia/values.yaml" %}
```yaml
onyxia:
  api:
    regions:
      [
        {
          "id": "kub",
          "name": "Kubernetes",
          "services": {
            "type": "KUBERNETES"
          }
        }
      ]
```
{% endcode %}

## Multi namespace

Each user gets a `user-<username>` namespace and each group a `projet-<group>` namespace (see `namespacePrefix` and `groupNamespacePrefix` in the region). Set `singleNamespace` to `false`:

{% code title="apps/onyxia/values.yaml" %}
```yaml
onyxia:
  api:
    regions:
      [
        {
          "id": "kub",
          "name": "Kubernetes",
          "services": {
            "type": "KUBERNETES",
            "singleNamespace": false
          }
        }
      ]
```
{% endcode %}

The chart then:

1. sets `authenticationMode` to `serviceAccountInTargetNamespace` in the region it passes to the API, unless you set another mode;
2. deploys the **onboarding**, which creates the namespaces;
3. creates a `ClusterRole` and a `ClusterRoleBinding` that only allow the API to impersonate the `onyxia-local` service account.

You need cluster-admin rights to install the chart in this layout, because it creates cluster-scoped RBAC.

### How `serviceAccountInTargetNamespace` works

The API never deploys services with its own identity. When the user opens Onyxia, the onboarding provisions their namespace with a dedicated service account. The API then impersonates the service account of the namespace it deploys to.

```
Onyxia web ──onboard──▶ onboarding ──creates──▶ namespace user-jdoe
                                                ├─ ServiceAccount onyxia-local
                                                └─ RoleBinding onyxia-local → admin

Onyxia web ──launch───▶ API ──impersonates system:serviceaccount:user-jdoe:onyxia-local──▶ helm install in user-jdoe
```

Each component gets only what it needs:

| Component  | Permissions created by the chart                                                                                                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| API        | `impersonate` on `serviceaccounts` named `onyxia-local`, cluster wide                                                                                                                                                           |
| Onboarding | create and patch `namespaces`, manage `resourcequotas`, create and patch `serviceaccounts` and `rolebindings`, and `bind` the `admin` ClusterRole, so it can create the `onyxia-local` `RoleBinding` without holding `admin` itself |
| Services   | whatever is bound to `onyxia-local` in their namespace: `admin` by default                                                                                                                                                      |

The API can only impersonate a service account named `onyxia-local`, and that account only has rights in its own namespace. A flaw in the API therefore cannot reach `kube-system` or the Onyxia namespace, unlike with the `serviceAccount` mode, where the API holds `cluster-admin`.

{% hint style="info" %}
Since the onboarding creates the namespaces, the API does not create any with this mode: it ignores `allowNamespaceCreation` and logs a warning if it is `true`.
{% endhint %}

### Customize the resources created in each namespace

The onboarding creates the resources listed in `onyxia.onboarding.env.onboarding.namespaceResources` in each namespace it provisions. `${onyxia.namespace}` is replaced with the namespace name. The chart default is:

{% code title="apps/onyxia/values.yaml" %}
```yaml
onyxia:
  onboarding:
    env:
      onboarding:
        namespaceResources:
          - |
            apiVersion: v1
            kind: ServiceAccount
            metadata:
              name: onyxia-local
          - |
            apiVersion: rbac.authorization.k8s.io/v1
            kind: RoleBinding
            metadata:
              name: onyxia-local
            subjects:
              - kind: ServiceAccount
                name: onyxia-local
                namespace: ${onyxia.namespace}
            roleRef:
              apiGroup: rbac.authorization.k8s.io
              kind: ClusterRole
              name: admin
```
{% endcode %}

To give services less than `admin`, bind another ClusterRole in the `RoleBinding`. The onboarding is only allowed to bind `admin`, so add your ClusterRole to the `bind` rule of `onyxia.onboarding.clusterRole.rules`:

{% code title="apps/onyxia/values.yaml" %}
```yaml
onyxia:
  onboarding:
    clusterRole:
      rules:
        # Keep the default rules from the chart values, and change the last one:
        - apiGroups: ["rbac.authorization.k8s.io"]
          resources: ["clusterroles"]
          verbs: ["bind"]
          resourceNames: ["onyxia-services"]
```
{% endcode %}

{% hint style="warning" %}
`rules` replaces the whole list. Copy every default rule from the chart's `values.yaml`, not only the one you change. The same applies to `namespaceResources`. If you add other kinds of resources to it, the onboarding needs the matching `create` and `patch` permissions.
{% endhint %}

### Rename the service account

The name `onyxia-local` appears in three places, which must stay in sync:

* `targetNamespaceServiceAccount` in the region (default `onyxia-local`), which tells the API whom to impersonate;
* `onyxia.onboarding.env.onboarding.namespaceResources`, where the onboarding creates it;
* `resourceNames` in `onyxia.api.clusterRole.rules`, which restricts impersonation to it.

If they differ, launching a service fails with a `forbidden` error: the API either cannot impersonate the service account, or impersonates one that does not exist.

## Other authentication modes

You can still set `authenticationMode` explicitly in the region:

| `authenticationMode` | What the chart creates                                                                                     | Use it when                                                                                                                                 |
| -------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `serviceAccount`     | single namespace: `admin` in the Onyxia namespace. Multi namespace: a `ClusterRoleBinding` to `cluster-admin` | you need the behavior of previous versions. In multi namespace, the API can do anything on the cluster: prefer `serviceAccountInTargetNamespace` |
| `impersonate`        | nothing                                                                                                    | Kubernetes RBAC is managed per user. The API runs Helm as the user (`--kube-as-user`), its service account needs the `impersonate` verb on `users` and `groups` |
| `tokenPassthrough`   | nothing                                                                                                    | the Kubernetes API server trusts your OIDC provider. The user's token is sent as is                                                         |

With `impersonate` and `tokenPassthrough`, the chart cannot guess the permissions to grant. Configure them with the values below.

## Override what the chart derives

Each of these values defaults to `null`, which means derived from the region. Set it to `true` or `false` to force it:

| Value                                  | Derived default                                                                              |
| -------------------------------------- | -------------------------------------------------------------------------------------------- |
| `onyxia.onboarding.enabled`            | `true` in multi namespace                                                                    |
| `onyxia.api.roleBinding.create`        | `true` in single namespace with `serviceAccount`                                             |
| `onyxia.api.clusterRole.create`        | `true` with `serviceAccountInTargetNamespace`                                                |
| `onyxia.api.clusterRoleBinding.create` | `true` with `serviceAccountInTargetNamespace`, or in multi namespace with `serviceAccount` |

Each binding can point to an existing ClusterRole with `clusterRoleName`, for example to bind the API to a ClusterRole managed outside the chart:

{% code title="apps/onyxia/values.yaml" %}
```yaml
onyxia:
  api:
    clusterRole:
      create: false
    clusterRoleBinding:
      create: true
      clusterRoleName: my-onyxia-api
```
{% endcode %}

{% hint style="info" %}
The chart only reads the first region, like the rest of its region-derived settings.
{% endhint %}
