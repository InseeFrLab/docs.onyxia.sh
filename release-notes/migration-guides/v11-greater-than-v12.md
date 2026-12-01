# 🔼 v11 -> v12

{% hint style="danger" %}
**Breaking changes**

* `api.serviceAccount.clusterAdmin` and `api.serviceAccount.existingClusterRole` have been removed from the chart.
* In multi namespace, Onyxia API is no longer `cluster-admin` by default.
{% endhint %}

v12 derives the Kubernetes permissions of Onyxia API from the region configuration.

For the new permission model, see [Namespaces and Permissions](../../admin-doc/namespaces-and-permissions.md).

## Migration guide

### Remove `clusterAdmin`

The chart fails if `api.serviceAccount.clusterAdmin` or `api.serviceAccount.existingClusterRole` is still set.

{% tabs %}
{% tab title="Single namespace" %}
Nothing else changes: Onyxia API still gets `admin` in the Onyxia namespace.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: false
```
{% endcode %}
{% endtab %}

{% tab title="Multi namespace" %}
The chart now deploys the onboarding and uses `serviceAccountInTargetNamespace` authentication: Onyxia API only impersonates the `onyxia-local` service account that the onboarding creates in each namespace.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: true
     regions:
       [
         {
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
{% endtab %}
{% endtabs %}

### Keep `cluster-admin` in multi namespace

To keep Onyxia API `cluster-admin`, set `authenticationMode` explicitly.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     regions:
       [
         {
           "services": {
             "singleNamespace": false,
+            "authenticationMode": "serviceAccount"
           }
         }
       ]
```
{% endcode %}

### Replace `existingClusterRole`

Bind your ClusterRole with `clusterRoleBinding.clusterRoleName`. In multi namespace, also set `authenticationMode` to `serviceAccount`: otherwise, Onyxia API impersonates `onyxia-local` and does not use your ClusterRole.

{% code title="apps/onyxia/values.yaml" %}
```diff
 onyxia:
   api:
     serviceAccount:
-      clusterAdmin: true
-      existingClusterRole: my-onyxia-api
+    roleBinding:
+      create: false
+    clusterRoleBinding:
+      create: true
+      clusterRoleName: my-onyxia-api
```
{% endcode %}

{% hint style="info" %}
Namespaces created before the migration do not contain `onyxia-local`. Users cannot launch services in them until the onboarding has created it.
{% endhint %}
