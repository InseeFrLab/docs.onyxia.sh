# 🔼 v11 -> v12

{% hint style="danger" %}
**Breaking changes**

* `api.serviceAccount.clusterAdmin` and `api.serviceAccount.existingClusterRole` have been removed from the chart. The chart fails if they are still set.
* In multi namespace, the API no longer gets `cluster-admin` by default: it uses `serviceAccountInTargetNamespace` authentication, and the onboarding creates the namespaces.
{% endhint %}

## Migration guide

### API permissions

The chart now derives the RBAC of the API and the onboarding from `onyxia.api.regions[0].services`. See [Namespaces and permissions](../../admin-doc/namespaces-and-permissions.md) for the details.

{% tabs %}
{% tab title="Single namespace" %}
Remove `clusterAdmin` from your values. Nothing else changes: the API still gets `admin` in the Onyxia namespace.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: false
```
{% endcode %}
{% endtab %}

{% tab title="Multi namespace (recommended)" %}
Remove `clusterAdmin` and `onboarding.enabled`. With `singleNamespace: false`, the chart deploys the onboarding and switches the API to `serviceAccountInTargetNamespace`: the API only impersonates the `onyxia-local` service account that the onboarding creates in each namespace.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: true
     regions:
       [
         {
           "id": "kub",
           "services": {
-            "singleNamespace": false,
-            "allowNamespaceCreation": true
+            "singleNamespace": false
           }
         }
       ]
-  onboarding:
-    enabled: true
```
{% endcode %}

{% hint style="warning" %}
Namespaces created by previous versions do not contain the `onyxia-local` service account. Users cannot launch services there until the onboarding has provisioned it.
{% endhint %}
{% endtab %}

{% tab title="Multi namespace, keep cluster-admin" %}
To keep the previous behavior, set the authentication mode explicitly. The chart then binds the API to `cluster-admin`.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: true
     regions:
       [
         {
           "id": "kub",
           "services": {
             "singleNamespace": false,
+            "authenticationMode": "serviceAccount"
           }
         }
       ]
```
{% endcode %}
{% endtab %}

{% tab title="Custom ClusterRole" %}
Replace `existingClusterRole` with `clusterRoleName` on the binding you need. In multi namespace, also set `"authenticationMode": "serviceAccount"` in the region: otherwise the API impersonates the `onyxia-local` service account and does not use your ClusterRole.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: true
-      existingClusterRole: my-onyxia-api
+    clusterRoleBinding:
+      create: true
+      clusterRoleName: my-onyxia-api
```
{% endcode %}
{% endtab %}
{% endtabs %}
