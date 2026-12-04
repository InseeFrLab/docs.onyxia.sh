# 🔼 v11 -> v12

{% hint style="danger" %}
**Breaking changes**

* Multinamespace : Onboarding features have been removed from Onyxia-API in favor of using the separate onboarding module ([https://github.com/onyxia-datalab/onyxia-backend](https://github.com/onyxia-datalab/onyxia-backend)) that was previously disabled by default
* Multinamespace : A new \`serviceAccountInTargetNamespace\` authentication mode has been added that rely on Onyxia-API impersonating a service account in the user's namespace. This mode is now enabled by default and the onboarding module now creates the required service account (\`onyxia-local\`) while creating the namespace
* `api.serviceAccount.clusterAdmin` and `api.serviceAccount.existingClusterRole` have been removed from the chart. Use the new \`api.clusterRole\` / \`api.roleBinding\` / \`api.clusterRoleBinding\` to fine tune the API permissions. By default it now only has permissions to impersonate \`onyxia-local\` serviceaccounts.
{% endhint %}

v12 chart now derives the Kubernetes permissions of Onyxia API from the region configuration.

For the new permission model, see [Namespaces and Permissions](https://app.gitbook.com/s/IDgJrwNOIfz1aB4GjZx0/admin-doc/namespaces-and-permissions).

## Migration guide

### Remove `clusterAdmin`

The chart fails if `api.serviceAccount.clusterAdmin` or `api.serviceAccount.existingClusterRole` is still set. Make sure to remove them if present.

### Make sure you use the new `serviceAccountInTargetNamespace`  authenticationMode

If you were specifying the `authenticationMode` in your region configuration, make sure to either remove it or set it to `serviceAccountInTargetNamespace` to benefit from the newest permission model and security split.

{% hint style="info" %}
Namespaces created before the migration do not contain the `onyxia-local` serviceaccount. Users already logged in during the update won't be able to start or list services until the new onboarding has created the namespace which is usually triggered by closing the browser's window or switching project
{% endhint %}

### Optional : Review the new onboarding module configuration

The onboarding features have been removed from the API and moved onto a separate onboarding pod. Everything has been pre-configured for you and, in most cases, you don't need to change anything for it to work.

### If you want to stick with the old permissions model

{% hint style="warning" %}
Please don't do the following unless you really really know what you are doing. The new permissions model is a lot more secure than having Onyxia-API run everything as ClusterAdmin
{% endhint %}

If you really really want to continue having Onyxia-API run with elevated permissions and use it's own serviceaccount for everything it does then you have to override `authenticationMode` explicitly to `serviceAccount` :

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

Bind your ClusterRole with `clusterRoleBinding.clusterRoleName`.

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
+      clusterRoleName: cluster-admin
```
{% endcode %}
