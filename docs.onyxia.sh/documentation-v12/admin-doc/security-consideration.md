---
description: Information about security considerations
icon: triangle-exclamation
---

# Security considerations

#### 1. Autolaunch Feature

The autolaunch feature empowers you to create HTTP links that automatically deploy an environment. This is an invaluable tool for initiating trainings effortlessly. However, exercise caution while using it as it could pose a security risk to the user. Consider disabling this feature if it doesn't suit your requirements or if security is a primary concern.

[Disable Autolaunch](https://github.com/InseeFrLab/onyxia/blob/0ffdc6da0e5934a5aba2d412baa2bee5a5046586/web/.env#L149C1-L189)

#### 2. Group Feature

Onyxia is primarily designed to allocate resources such as a namespace and an S3 bucket to an individual user for work purposes. Additionally, it incorporates a feature that allows multiple users to share access to the same resources within a project. While this can be extremely beneficial for collaboration, be aware that it might be exploited by a malicious user within the group to leverage the privileges of another project member. Always monitor shared resources and maintain proper user access control to prevent such security breaches.

##### 3. Crafted Helm Charts

Onyxia API runs `helm install` with the user's values. Kubernetes doesn't check what the chart does, only whether the identity applying it is allowed to. **Whatever that identity can create, a user can create.**

A value that isn't quoted lets a user inject manifests:

```yaml
# values.yaml sent by the user
kubernetes:
  role: "view\n---\napiVersion: rbac.authorization.k8s.io/v1\nkind: ClusterRoleBinding\n..."
```

```yaml
# vulnerable
name: {{ .Values.kubernetes.role }}
# safe
name: {{ .Values.kubernetes.role | quote }}
port: {{ .Values.networking.service.port | int }}
```

If you maintain catalog charts, `quote` every string and `int` every number a user can fill. The JSON schema doesn't protect you: values can be sent straight to the API.

Casting only takes one forgotten value to fail, and does nothing against a malicious chart. **The real safeguard is keeping Onyxia API's permissions low:**

* Use `serviceAccountInTargetNamespace` (the default in multi namespace). Never `serviceAccount` in multi namespace: Onyxia API is then `cluster-admin`.
* Bind `onyxia-local` to a narrower ClusterRole than `admin`.
* Only add catalogs you trust.
* Enforce [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) or Kyverno to block privileged pods and `hostPath`.

See [namespaces-and-permissions.md](namespaces-and-permissions.md "mention")

