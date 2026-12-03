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

To launch a service, Onyxia API runs `helm install` with the chart of a catalog and the values chosen by the user. Kubernetes does not know which chart is being applied: it only checks that the identity used by Onyxia API is allowed to create each resource. A crafted chart, or crafted values for a chart that renders them loosely, can therefore create any resource that this identity is allowed to create, for example:

* a `RoleBinding` or a `ClusterRoleBinding` granting more rights to the user;
* a `Secret` read from, or a pod deployed into, another user's namespace;
* a privileged pod, or a pod mounting a `hostPath`, to escape to the node.

A chart renders values loosely when it interpolates them without quoting them, as in `name: {{ .Values.kubernetes.role }}`. A value containing a newline followed by `---` then closes the current manifest and starts a new one, written by the user. The form of Onyxia Web and the JSON schema of the chart do not prevent this, since the user can send any values to Onyxia API.

If you write or maintain catalog charts, cast every value a user can fill before rendering it:

* `| quote` on strings, for example `name: {{ .Values.kubernetes.role | quote }}`;
* `| int` on numbers such as ports, for example `port: {{ .Values.networking.service.port | int }}`;
* inside a block scalar, where `quote` would corrupt the content, strip the newlines from the value instead.

The charts of the [InseeFrLab catalogs](https://github.com/InseeFrLab/helm-charts-interactive-services) do this through their library chart.

Casting values protects against crafted values, not against a crafted chart, and one forgotten value is enough. What finally bounds the risk is the Kubernetes permissions of the identity that applies the chart. Keep them as low as possible:

* In multi namespace, use the `serviceAccountInTargetNamespace` authentication mode, the chart's default. Onyxia API then only impersonates the `onyxia-local` service account of the target namespace, which has no rights outside it. Avoid `serviceAccount`, where Onyxia API is `cluster-admin` and any chart can take over the cluster.
* Bind `onyxia-local` to a ClusterRole that only allows the resources your catalogs need, rather than `admin`.
* Only add catalogs whose charts you trust, and review them when you upgrade them.
* RBAC does not restrict what a pod can do on its node. Enforce [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) or a policy engine such as Kyverno in the users' namespaces to reject privileged pods and `hostPath` volumes.

See Namespaces and Permissions to choose the authentication mode and the permissions granted to Onyxia API and to the onboarding.
