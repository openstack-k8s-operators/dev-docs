# NetworkPolicy and MultiNetworkPolicy Architecture Guide

This document defines the architecture and implementation standards for managing `NetworkPolicy` and `MultiNetworkPolicy` resources across Kubernetes Operators targeting OpenShift Container Platform (OCP) 4.22 and later.

## 1. Core Kubernetes NetworkPolicy Mechanics

By default, Kubernetes cluster networking allows unrestricted pod-to-pod communication across all namespaces. A `NetworkPolicy` (`networking.k8s.io/v1`) acts as a namespace-scoped, pod-level firewall operating at OSI Layers 3 and 4.

* **Allow-List Model:** Once any `NetworkPolicy` selects a pod, all ingress or egress traffic (according to `spec.policyTypes`) not explicitly permitted by a rule is blocked. Ingress from the pod's local node is always allowed, even when no ingress rule permits it.
* **Additive Evaluation:** Policies never override or conflict with one another. When multiple policies select the same pod, the effective policy is the **union** of all allowed traffic.
* **CNI Enforcement:** A compatible CNI plugin (such as OVN-Kubernetes in OpenShift) must enforce the rules.

### Policy Selectors & Pitfalls

| Selector | Scope | Typical Usage |
| :--- | :--- | :--- |
| `podSelector` | Pods with matching labels in the same namespace. | Allow service-to-service communication within the namespace. |
| `namespaceSelector` | All pods in namespaces matching the label selector. | Allow ingress from `openshift-ingress` or `openshift-monitoring`. |
| `ipBlock` | CIDR IP ranges, intended for destinations outside the cluster (OVN-Kubernetes also matches pod IPs inside the cluster against `ipBlock`). | Allow egress to external services or literal IP endpoints. |

* **AND vs. OR YAML Semantics:** Separate list items prefixed with a hyphen (`-`) evaluate as logical **OR**. Combining `namespaceSelector` and `podSelector` under a single list item evaluates as logical **AND** (matching only pods with those labels inside that specific namespace).
* **Always set `policyTypes` explicitly:** `policyTypes` defaults to `["Ingress"]`, plus `["Egress"]` only when egress rules are present. An egress-only policy that omits `policyTypes` therefore also selects the pod for Ingress and, with no ingress rules, denies all ingress. The lib-common helper (`normalizeSpec` in `modules/common/networkpolicy/networkpolicy.go`) mirrors this defaulting, so operators building policies programmatically inherit it.
* **Egress DNS Requirement:** Whenever `Egress` is included in `policyTypes`, explicitly allow DNS traffic so service discovery continues to function (see [Cluster DNS](#41-ovn-kubernetes-traffic-paths--cluster-policies) for the exact ports and selectors).

---

## 2. Agreed Operator Architecture

To avoid CRD schema bloat and preserve clean ownership boundaries, operators and users split responsibilities using Kubernetes' native additive evaluation model:

| Policy Category | Owner & Lifecycle | Scope |
| :--- | :--- | :--- |
| **Operator Default `NetworkPolicy`** | Reconciled by the service/infra operator via `CreateOrPatch` / `CreateOrUpdate` (using the shared `lib-common` helper from [PR #806](https://github.com/openstack-k8s-operators/lib-common/pull/806)) with `metadata.ownerReferences` pointing to the parent CR. | Minimum ingress/egress required for the workload to run: internal component traffic, DNS, monitoring/ingress paths, and dynamic egress derived from CR fields. |
| **Custom User `NetworkPolicy` & `MultiNetworkPolicy`** | Created and maintained out-of-band by users/administrators without `ownerReferences`. | Environment-specific traffic additions, third-party integrations, and all secondary Multus network interface policies. |

### Operator Implementation Standards

1. **Use the Shared `lib-common` NetworkPolicy Helper:** Service and infrastructure operators should use the standardized `NetworkPolicy` reconciliation helper introduced in `openstack-k8s-operators/lib-common` ([PR #806](https://github.com/openstack-k8s-operators/lib-common/pull/806)) rather than re-implementing custom `CreateOrPatch` / `CreateOrUpdate` boilerplate per operator.
2. **No Inline Policy Rules in CRDs:** Do not add raw ingress/egress rule lists to operator CRDs. The only policy-related CRD field (in `OpenStackControlPlane` and each service spec; the `OpenStackBackupConfig` fields in section 5 only control labeling for backup) is the `networkPolicy.mode` switch described in [Rollout, Upgrade & the `networkPolicy.mode` Switch](#rollout-upgrade--the-networkpolicymode-switch). Keep operator defaults strictly scoped to least-privilege baseline connectivity so users only need to add rules out-of-band.
3. **Treat Pod Selector Labels as a Public, Immutable Interface:** Because users create out-of-band `NetworkPolicy` and `MultiNetworkPolicy` manifests that select operator-managed pods via `spec.podSelector.matchLabels`, existing pod labels (such as `service`, `component`, or other operator-specific labels—even where they do not follow `app.kubernetes.io/*` conventions) now form a **public API contract**. Operators must document which pod labels are supported selectors and **must not rename, remove, or alter them at will** across releases, as doing so will silently break user-defined network policies.
4. **Preserve Metadata in `CreateOrPatch` / `CreateOrUpdate`:** Merge operator-managed labels via `util.MergeStringMaps(operatorLabels, np.Labels)` rather than overwriting `np.Labels` wholesale so external labels are preserved.

### Egress Rules Derived from Existing CR Fields

Operators do **not** add new endpoint or egress fields to service CRDs or to `OpenStackControlPlane`. When an *existing* functional field of a service CR already points to an endpoint the workload needs (for example a registry, storage, or Git repository URL), the operator may derive a matching egress rule in its owned `NetworkPolicy`. Because `OpenStackControlPlane` embeds the service specs, no `OpenStackControlPlane` change is needed. Whether a rule is derived depends on how the host is given:

| Host in the CR | Operator behavior |
| :--- | :--- |
| In-cluster service with a selector (`*.svc`, `*.svc.cluster.local`) | Emit a `namespaceSelector` + `podSelector` peer, taking the pod labels from the target `Service`'s `spec.selector` (not from a DNS lookup). For the port, map the derived (Service) port to that `Service` port's `targetPort`, because policies are evaluated after service translation; a named `targetPort` can be used as-is since `NetworkPolicy` supports named ports. If the target namespace restricts ingress, the target's own `NetworkPolicy` must also allow this traffic; that is the target operator's responsibility. |
| In-cluster service without a selector (manually managed endpoints, or `type: ExternalName`) | **No operator rule.** The backends are external or user-managed; handle like an external FQDN. |
| Literal IP address outside the cluster | Emit a targeted `ipBlock` (`/32` or `/128`) on the derived port. Literal Service ClusterIPs and pod IPs are not supported as CR endpoints (traffic is translated to changing pod IPs); reference in-cluster services by their DNS name (rows above). |
| External FQDN | **No operator rule.** The user creates a custom `NetworkPolicy` with the IP ranges they have verified for that endpoint. |

* **FQDNs Are Not a Source for `ipBlock` Ranges:** Standard `NetworkPolicy` is L3/L4 only and has no FQDN selector. Operators must not resolve a hostname to derive `ipBlock` CIDRs. DNS answers can change on every lookup (CDNs, load-balanced or geo-DNS endpoints), which leads to continuous reconcile loops and stale rules.
* **Never Fall Back to a Port-Only Rule:** An egress rule with `ports:` but no `to:` allows that port to every destination, including all pods in the cluster. Do not emit one as a substitute for an FQDN destination.
* **Port Derivation:** For the cases where the operator does emit a rule, use the explicit port from the URL if present. Otherwise derive it from the URL form:

  | URL form | Port |
  | :--- | :--- |
  | `https://host/...` | TCP 443 |
  | `http://host/...` | TCP 80 |
  | `ssh://[user@]host[:port]/...` | TCP 22 |
  | `[user@]host:path` (scp-style, no scheme) | TCP 22 |
  | `git://host/...` | TCP 9418 |

  If the URL cannot be parsed, treat it as a reconcile error. Never fall back to an allow-all rule.
* **Document Derived Rules:** Each operator documents which CR fields produce derived egress rules and which external endpoints the user must cover with a custom `NetworkPolicy`.

### Rollout, Upgrade & the `networkPolicy.mode` Switch

Enabling default policies on a running deployment changes every selected pod from allow-all to allow-list at once. Traffic with no derived rule, for example egress to an external FQDN endpoint or ingress from a source outside the pod network, is dropped until the user adds a custom policy. Kubernetes has no dry-run mode for `NetworkPolicy`, so users cannot find out beforehand what would break. Operators therefore must not turn default policies on for an existing deployment as a side effect of an update.

**The switch.** Policy enforcement is controlled by one enum, following the same global-plus-override model as `nodeSelector`. An enum is used instead of a boolean so the direction can be staged and further states can be added later without an API change.

| Field | Type | Meaning |
| :--- | :--- | :--- |
| `OpenStackControlPlane.spec.networkPolicy.mode` | `*NetworkPolicyMode` | Global setting for all services. |
| `<service>.template.networkPolicy.mode` | `*NetworkPolicyMode` | Per-service override. `nil` inherits the global setting; an explicit value wins. |

| Mode | `spec.policyTypes` of the operator-owned policy | Effect |
| :--- | :--- | :--- |
| `Disabled` | none (policy is deleted, except a preserved pre-existing policy, see operator requirement 5) | No operator-owned policy; traffic is unrestricted unless the user created policies. |
| `Ingress` | `["Ingress"]` | Only ingress is restricted; egress rules are not emitted. |
| `Egress` | `["Egress"]` | Only egress is restricted; ingress rules are not emitted. |
| `IngressEgress` | `["Ingress", "Egress"]` | Full default policy. |

The field is a struct, not a pointer (`networkPolicy: {mode: ...}`), so further settings can be added later and an unset mode is `mode: nil`. Every service template carries it: each entry of map-based templates and each template of multi-template services. The enum is validated with `+kubebuilder:validation:Enum`.

* **Global default (admission webhook):** Defaulting applies to the global field only and depends on the operation and on the previous object, so it must live in the `OpenStackControlPlaneCustomDefaulter`. The admission request provides the operation and the previous object (detecting CREATE with `r.UID == ""` alone is not enough, because it cannot see the previous object):

  | Operation | New object's field | Previous object's field | Result |
  | :--- | :--- | :--- | :--- |
  | CREATE | unset | n/a | set to `IngressEgress` (greenfield deployments are protected) |
  | UPDATE | unset | set | copy the previous value, so an update that drops the field (`oc replace`, a GitOps PUT) does not change the mode |
  | UPDATE | unset | unset | set to explicit `Disabled` (existing deployments are not changed by an upgrade) |
  | any | set | any | left unchanged |

  Users should still write `networkPolicy.mode` explicitly in their manifests instead of relying on the default. The field must be a pointer with **no** `+kubebuilder:default` marker. CRD schema defaults also apply when stored objects are read, which would enable policies on every existing deployment.
* **Per-service resolution (controller):** The control-plane controller resolves the effective value in memory in `internal/openstack/<service>.go`, before the `CreateOrPatch` of the service CR (`if Template.NetworkPolicy.Mode == nil { ... = global }`), the same way `NodeSelector` is propagated. Resolution is needed everywhere a service takes a template: for each entry of map-based templates (Galera, RabbitMQ, Memcached, Redis, and others) and for each template of services that have several (for example OVN), exactly as `nodeSelector` is handled today. Changing the global setting therefore takes effect for all services that have no explicit override. Service operators treat an unset value as `Disabled` and need no inheritance logic or defaulting webhook of their own.
* **Services with sub-CRs:** The user-visible contract is the same for every service: the service-level mode (its `template.networkPolicy.mode`, or the inherited global) applies to all pods of that service. How it reaches the pods is the decision of the service operator team: the policy must be created by the controller that owns the workload pods, because it must carry `ownerReferences` to the CR whose deletion removes those pods (the swift-operator `SwiftStorage` controller already does this). If sub-CRs own the pods (for example `NovaAPI`, `CinderAPI`), the service operator passes the mode down to them the way it propagates `nodeSelector` and `topologyRef`. A separate per-sub-CR override is not part of this design.
* **Why the global value is persisted as an explicit `Disabled`:** A DR restore recreates the CRs, and every CR then goes through CREATE. A stored `nil` would be defaulted to `IngressEgress` on restore and enable policies on an environment that never opted in, before or without the user's own policies being re-applied (see [Backup & Restore Integration](#5-backup--restore-integration-oadp--openstackbackupconfig)). An explicit stored `Disabled` survives the restore.
* **Persisting the value on existing control planes:** After an upgrade nothing else writes the control-plane spec, so the webhook would not run until a user edits the CR. The control-plane controller therefore triggers an update through its existing webhook-trigger mechanism (an annotation write that makes the API server run the webhook): when the global mode is unset on an existing object, it triggers and returns. The trigger must run on every upgrade path, including the minor-update path that does not go through the normal reconcile, and before any in-memory spec change (next bullet). The webhook then stores `Disabled` (table above).
* **No metadata write after the in-memory resolution:** The deferred `PatchInstance` of the control-plane controller builds a merge patch on the main resource whenever the metadata changed, and that patch would also persist the in-memory spec changes (see the comment "This must stay the only metadata write..." in `openstackcontrolplane_controller.go`). Persisted per-service resolved modes would pin every service to the value at that time, and later changes of the global mode would no longer reach them. The webhook-trigger annotation above, and any other annotation, label or finalizer write, must therefore happen before the resolution and return early.
* **Effect of changing the mode:** `NetworkPolicy` takes effect without a pod restart. Moving between `Ingress`, `Egress` and `IngressEgress` patches the same policy object (`policyTypes` and rule sections), so there is no window without a policy. Only `Disabled` deletes it. This makes the switch usable for staged rollout, for isolating whether an ingress or egress rule causes a problem, and for rollback.
* **Staging reduces the blast radius, it does not make a direction safe.** Egress is the larger risk because external endpoints get no derived rule. Ingress can also break traffic from sources the operator cannot know, such as nodes outside the cluster or routes and load balancers, so verify both directions.

**Shared type and helper (lib-common).** The `lib-common` `NetworkPolicy` helper takes a fully built `networkingv1.NetworkPolicy` and honors the `policyTypes` it is given (it only applies the API server defaults when `policyTypes` is empty). It therefore needs no change to support the modes, but operators would each have to translate a mode into `policyTypes` and drop the rule sections of the disabled direction. To avoid that repetition, `lib-common` should also provide, next to the existing helper:

* the shared `NetworkPolicyMode` type with its enum validation, so every service CRD uses the same values;
* a small function that applies a mode to a built policy spec: set `policyTypes` from the mode and clear the `Ingress` or `Egress` rules of a direction that is not enforced. Rules for a direction missing from `policyTypes` are ignored by the API server anyway, so clearing them keeps the object honest and avoids confusing readers.

The existing `Delete` method covers the `Disabled` mode. The helpers have landed as pre-work and had no users at the time of writing, so these additions do not affect existing callers.

**Operator requirements**

1. Honor the resolved mode. For `Disabled` (except as described in requirement 5), delete the operator-owned `NetworkPolicy` objects (by name with the `lib-common` `Delete` method; if a release renames a policy, delete the old name explicitly). For the other modes, build the policy and apply the mode with the shared helper. Report the `NetworkPolicyReady` condition as ready with a message naming the enforced direction(s) or stating that policies are disabled, not as an error.
2. Add the pointer field to the service spec without a CRD default; do not implement per-service defaulting in the service operator.
3. Resolve the inherited value in the control-plane controller before building the service CR, and do not persist the resolved value into the control-plane spec.
4. Document, per operator, the CR fields that produce derived egress rules and the external endpoints the user must cover (see [Document Derived Rules](#egress-rules-derived-from-existing-cr-fields)).
5. Operators that already create a workload policy (currently the `SwiftStorage` controller in swift-operator) put it under the same switch without service-specific handling in the control-plane defaulter, but must not remove it on upgrade: while the mode is `Disabled`, the pre-existing policy is kept as it is, so upgraded deployments keep the protection they have today. This preservation is a one-time compatibility step, not a permanent exception, because otherwise `Disabled` would never mean "off" for that service and the switch would lose its use for maintenance and troubleshooting:
   * The control-plane defaulter cannot tell an implicit `Disabled` (set on upgrade) from one chosen by the user, so the state is kept on the policy object itself. A legacy policy created by an older operator version carries no marker.
   * When the user sets an enabled mode, the operator adopts the policy and marks it (for example with a label or annotation; the exact form is the service team's decision). The new default takes over the pre-existing one, or is a no-op if both are identical.
   * With the mode `Disabled`, an adopted (marked) policy is deleted like for any other service. An unmarked legacy policy is kept only while the preserve default is set. From the first adoption on, the service follows the normal switch behavior, including later disable and re-enable.
   * Upgraded deployments are identified with the existing `ServiceDefaults` mechanism, using one generic key, `PreserveNetworkPolicy`, shared by all services so that further services with a legacy policy need no new mechanism: a version-keyed default in `OpenStackVersion.status.serviceDefaults` that the openstack-operator translates into an internal annotation on the service CR (the pattern already used for the Glance WSGI default). Services without a legacy policy ignore it. What the service operator does with it (passing it to sub-CRs, the form of the marker, how it adopts the policy) is the decision of the service team. Because the marker lives on the policy, re-applying the annotation on every reconcile cannot undo an adoption.
   * The release notes must state that preserved policies stay in place until the user sets a mode. The key can be dropped in a later release once this has been announced.

**Behavior to expect**

* A new service added to an existing control plane inherits the global setting, which is `Disabled` once the first reconcile after the upgrade has persisted it (see above), so services are not protected inconsistently.
* An existing control plane that is deleted and recreated without the field (for example from the original pre-upgrade manifest) is a CREATE and gets `IngressEgress`. A restore from backup keeps the stored value, because a restore is only supported on the same operator version the backup was taken with (see the [backup and restore guide](backup-restore/user-guide.md)).
* A service CR created outside the control plane, without the field, behaves as `Disabled`.
* The service CRDs are installed together with the openstack-operator, so an operator never runs against a CRD without the field. During the rollout a service operator that is not yet updated ignores the field, which is equivalent to `Disabled`. A future CRD version bump with a conversion webhook must round-trip an unset value and `Disabled` as different values and must not default the field.

**Administrator procedure for enabling policies on an existing deployment**

1. Inventory the external endpoints the services use (registries, Git, LDAP, external storage, and others) and compare them with the derived rules documented by each operator.
2. Create the required custom `NetworkPolicy` and `MultiNetworkPolicy` objects out-of-band first (see section 3 and the cluster-scoped policies in section 4.1).
3. Pick one non-critical service and set its per-service mode to `Ingress` while the global setting is `Disabled`. Verify the workload and its dependencies.
4. Move that service to `IngressEgress` and verify again.
5. Repeat for the remaining services, or set the global mode once all services are covered, then remove the per-service overrides so that the global mode applies.
6. To roll back, step the affected service (or the global mode) back to `Ingress` or to `Disabled`. Operator-owned policies are updated or removed immediately; custom policies are not touched.

**Release-note requirement.** Every release that adds default policies for a service, or changes its derived rules, must state in the release notes: the affected services, the derived egress rules, the endpoints the user must cover with custom policies, and how to enable and roll back with `networkPolicy.mode`.

---

## 3. Multus CNI & Secondary Interfaces

Standard `NetworkPolicy` resources only govern the primary interface (`eth0`) and ignore secondary interfaces (`net1`, `net2`, etc.) attached via **Multus CNI**. Secondary interfaces are secured using `MultiNetworkPolicy` (`k8s.cni.cncf.io/v1beta1`, CRD `multi-networkpolicies.k8s.cni.cncf.io`).

* **Out-of-Band User Responsibility:** Operators do not create or reconcile `MultiNetworkPolicy` resources. Users deploy standalone `MultiNetworkPolicy` objects targeting the workload's documented pod labels and binding to the target `NetworkAttachmentDefinition` (NAD) via the annotation `k8s.v1.cni.cncf.io/policy-for: "<nad-name>"`.
* **Portable `policy-for` Annotations:** When the NAD resides in the same namespace as the pod, users should specify `"<nad-name>"` without a namespace prefix so the policy stays portable and resolves the NAD in whatever namespace it is applied to.

### Reference Manifest: Out-of-Band MultiNetworkPolicy

```yaml
apiVersion: k8s.cni.cncf.io/v1beta1
kind: MultiNetworkPolicy
metadata:
  name: workload-secondary-policy
  namespace: openstack
  annotations:
    k8s.v1.cni.cncf.io/policy-for: "my-nad"
spec:
  podSelector:
    matchLabels:
      service: my-workload
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.100.0/24
      ports:
        - protocol: TCP
          port: 9000
  # With Egress in policyTypes, only the destinations listed here are reachable
  # on this secondary network; an empty list would deny all egress.
  egress:
    - to:
        - ipBlock:
            cidr: 192.168.100.0/24
      ports:
        - protocol: TCP
          port: 5672
```

---

## 4. OpenShift 4.22+ Platform Specifics

OpenShift Container Platform 4.22+ uses **OVN-Kubernetes** as its default primary CNI and includes built-in Multus support with specific platform behaviors:

### 4.1 OVN-Kubernetes Traffic Paths & Cluster Policies

* **OpenShift Ingress Router:** Workloads exposed via an OpenShift `Route` receive traffic from `openshift-ingress`. Default ingress rules for HTTP/HTTPS endpoints must match namespace label `policy-group.network.openshift.io/ingress: ""`.
* **OpenShift Monitoring:** Prometheus scrapes metrics from `openshift-monitoring` and `openshift-user-workload-monitoring`. Default ingress rules for metrics endpoints must allow namespaces labeled `network.openshift.io/policy-group: monitoring`.
* **Cluster DNS:** CoreDNS runs in `openshift-dns` rather than `kube-system`. Pods query the `dns-default` service on port `53`, which forwards to the CoreDNS pods on port `5353`. OVN-Kubernetes evaluates `NetworkPolicy` after this service translation, so the pod port (`5353`) is the one that is enforced. Default egress rules must allow **UDP and TCP on both `53` and `5353`** to `namespaceSelector: kubernetes.io/metadata.name: openshift-dns`. Keeping `53` makes the rule portable to upstream Kubernetes.
* **AdminNetworkPolicy Hierarchy:** OVN-Kubernetes evaluates cluster-scoped `AdminNetworkPolicy` (ANP) first, namespace-scoped `NetworkPolicy` second, and `BaselineAdminNetworkPolicy` (BANP) last. Cluster administrators use ANP for mandatory platform guardrails without modifying operator CRs.

### 4.2 MultiNetworkPolicy Constraints & Enablement in OCP 4.22+

* **Opt-In Feature:** `MultiNetworkPolicy` is disabled by default until a cluster administrator enables `spec.useMultiNetworkPolicy: true` on `network.operator.openshift.io/cluster`.
* **nftables Backend:** Starting with OCP 4.22, `MultiNetworkPolicy` is enforced with nftables instead of iptables; the API and user-facing configuration are unchanged ([4.22 release notes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/release_notes/ocp-4-22-release-notes), [multus-networkpolicy](https://github.com/openshift/multus-networkpolicy)). Rules are injected into each target pod's network namespace.
* **Supported Secondary Networks:** [OCP 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html-single/multiple_networks/index#configuring-multi-network-policy) enforces policies for NADs backed by SR-IOV (kernel NICs only, not DPDK), MacVLAN, IPVLAN, Bond CNI over SR-IOV, and OVN-Kubernetes secondary networks. Interfaces that bypass the kernel network stack (e.g. DPDK) are not filtered, since rules are applied via netfilter in the pod's network namespace.
* **IPv6:** The CNO manages the `multi-networkpolicy-custom-rules` ConfigMap in `openshift-multus`, which allows ICMPv6 NDP and RA/RS; users do not create it.
* **Peer Selectors:** Prefer `ipBlock` peers. `podSelector`/`namespaceSelector` peers depend on the controller knowing the peer pods' secondary-network IPs; verify behavior for NADs without IPAM on the target release.

**Enablement Procedure:**

1. Ensure Multus is active (`disableMultiNetwork: false`) and patch the Cluster Network Operator:
   ```bash
   oc patch network.operator.openshift.io cluster --type=merge -p '{"spec":{"useMultiNetworkPolicy":true}}'
   ```
2. Wait for the `network` ClusterOperator rollout to complete (`PROGRESSING=False`, `AVAILABLE=True`):
   ```bash
   oc get co network -w
   ```
3. Verify the CRD (`multi-networkpolicies.k8s.cni.cncf.io`) is registered:
   ```bash
   oc get crd multi-networkpolicies.k8s.cni.cncf.io
   ```

---

## 5. Backup & Restore Integration (OADP / OpenStackBackupConfig)

Under the **Full Backup, Selective Restore** model, OADP backs up the entire `openstack` namespace (Velero Backup `openstack-backup-resources-<timestamp>`) while `OpenStackBackupConfig` labels user-provided resources with `backup.openstack.org/restore: "true"` for selective restoration.

### Policy Backup & Restore Matrix

The matrix describes the behavior once the `OpenStackBackupConfig` change in [Required Controller & DR Operational Integration](#required-controller--dr-operational-integration) is implemented. Until then, custom `NetworkPolicy` and `MultiNetworkPolicy` objects are not labeled for restore and must be re-applied manually after a DR restore; otherwise the intended (secondary-)network isolation is lost.

| Resource | `ownerReferences` | Restored by OADP? | Restore Mechanism |
| :--- | :--- | :--- | :--- |
| **Operator Default `NetworkPolicy`** (static + CR-derived) | Yes | **No** (excluded by `OpenStackBackupConfig`) | Recreated automatically via the `lib-common` `CreateOrPatch` / `CreateOrUpdate` helper when restored parent CRs reconcile. |
| **User Custom `NetworkPolicy`** | No | **Yes** (`restore-order: "10"`) | Labeled automatically by `OpenStackBackupConfig` and restored in Order 10 (Foundation) before control-plane services start. |
| **User Custom `MultiNetworkPolicy`** | No | **Yes** (`restore-order: "10"`) | Labeled automatically by `OpenStackBackupConfig` (when CRD is present) and restored in Order 10 alongside `NetworkAttachmentDefinitions`. |

### Required Controller & DR Operational Integration

1. **Extend `OpenStackBackupConfig` Spec & Reconciler (proposed in [openstack-operator PR #2270](https://github.com/openstack-k8s-operators/openstack-operator/pull/2270)):** Add `NetworkPolicies` and `MultiNetworkPolicies` fields of type `ResourceBackupConfig` (default `labeling: enabled`) to `OpenStackBackupConfigSpec`, alongside the existing `Secrets`, `ConfigMaps`, and `NetworkAttachmentDefinitions` fields. Reconcile both resource types in `openstackbackupconfig_controller.go` through the same `shouldLabelResource` path used for NADs, which labels only objects **without `ownerReferences`** with `restore: "true"` and the configured restore order (default `DefaultRestoreOrder`, `"10"`).
2. **Guard `MultiNetworkPolicy` Watch & Listing with API Discovery:** Check whether `multi-networkpolicies.k8s.cni.cncf.io` is registered (or handle `meta.IsNoMatchError`) in `OpenStackBackupConfig` so clusters without `useMultiNetworkPolicy: true` do not fail backup labeling reconciliation.
3. **Target DR Cluster Prerequisite:** Before running OADP Restore Order 10 on a fresh DR cluster that uses secondary network policies, ensure `spec.useMultiNetworkPolicy: true` is enabled on `network.operator.openshift.io/cluster` so Velero can restore `MultiNetworkPolicy` objects cleanly.
