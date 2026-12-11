# Restricting who can create service CRs

## Overview

Several service operators create a ServiceAccount and a Role in the namespace
of the CR they reconcile. The Role grants `use` of an elevated
SecurityContextConstraint (SCC): `privileged` (cinder, designate, glance,
ironic, octavia, ovn), `hostmount-anyuid` (horizon) or `anyuid` (most of the
others on 18.0; on `main` many operators moved to `nonroot-v2` when kolla was
removed). The operators also run container images taken from the CR spec in
those pods.

Nothing checks who created the CR. Anyone who can create one of these CRs in a
namespace can use the minted ServiceAccount from their own pod and get a
privileged pod on a node. This document describes how we close that with one
`ValidatingAdmissionPolicy` shipped by openstack-operator, with no change in
the service operators.

## Background

### How a user gets access to the CRs

OLM (OLMv0) creates aggregated ClusterRoles for the CRDs a CSV owns and labels
them for the default `admin` and `edit` roles. A user with namespace-scoped
`edit` can therefore create the owned CRs, for example an
`OpenStackControlPlane`. openstack-operator then creates the service CRs as
itself, and the service operators mint the RBAC. This is the platform side of
the problem; see the Red Hat security bulletin RHSB-2026-022 and the OLMConfig
opt-in that stops the aggregation.

What we ship, as far as we verified:

* the CSV of openstack-operator owns the top level CRDs (`OpenStackControlPlane`,
  `OpenStackClient`, `OpenStackVersion`, the dataplane CRDs, ...), so OLM
  aggregates permissions for those
* all the CRDs, the top level ones as well as the service CRDs (`cinders`,
  `glances`, ...), are applied at runtime by openstack-operator from
  `bindata/crds`. The service CRDs are not in the OLM bundle, so OLM does not
  aggregate permissions for them
* the only CRD that is not in `bindata/crds` is the `OpenStack` CR
  (`operator.openstack.org`) that drives the init controller. It is owned by the
  CSV, so it is aggregated into `edit` and `admin` as well. It is guarded on
  **create only**, see "Why the `OpenStack` CR is guarded on create only"

So the realistic path for a non-admin user is through the `OpenStackControlPlane`, and a
service CR is only creatable by an admin or by someone an admin granted access
to on purpose.

### Why the operators cannot fix it

`common_rbac.ReconcileRbac` (lib-common) only sees the CR, never the
requester, so it cannot tell a user from openstack-operator. Admission is the
only place the requester is known.

## Goals

* Only trusted requesters can create or change the spec of the CRs of the
  openstack-k8s-operators API groups. This covers the service CRs and the top
  level CRs of openstack-operator, and also NetConfig, the test-operator CRs and
  the rest: one rule for all, no list of exceptions.
* An admin makes a user, group or service account trusted with one
  RoleBinding, so running a cloud does not need cluster-admin.
* Existing deployments keep working: no change for existing resources,
  upgrades, the ctlplane reconcile, or anyone who is cluster-admin (see
  Backward compatibility for who is affected).
* No change in the service operators, and the same change can be backported to
  `18-stable`, where pods still use kolla and need `anyuid` for sudo.

## Non-goals

* Changing the SCCs the services use.
* Replacing the platform fix. The OLMConfig opt-in is a manual admin step and
  stays one.
* Per operator allowlists or webhooks (see Alternatives).
* Controlling who may use a service account that already exists (see Scope
  and assumptions).
* Removing RBAC that was minted before the fix (see Existing exposure).
* Telling the CRs apart by how dangerous they are. Some are not (NetConfig),
  but a single rule is easier to reason about, to test and to keep correct than
  a list that has to be maintained for every new CRD.

## Scope and assumptions

The policy controls who can **create or change CRs**. It does not control who
can run pods with a service account that an operator already created. OpenShift
admits a pod when either the requesting user or the pod's service account may use
the SCC, so a user who can create pods in a namespace that already holds a
`cinder-<name>` service account with `use` on the privileged SCC can run a
privileged pod with it, without touching any CR.

This design therefore assumes:

* **The control plane namespace is an administrative namespace.** Anyone with
  `edit` or `admin` there is already trusted at the privileged level, so these
  roles must not be given to non-admin users. People who have to manage the control
  plane get the trusted requester role (below), not namespace `edit`.
* **The operator namespace is an administrative namespace.** The policy trusts
  the controller service accounts of the operators in it (the operators create
  their child CRs as their own accounts), so whoever can act as one of them
  passes the check. Nobody but administrators may hold **any** write, exec,
  attach, debug or Secret right in that namespace, neither through a Role nor
  through a ClusterRole. The ways to act as a controller account are many, for
  example: creating or patching pods and workload controllers (a changed pod
  template runs as the controller account), `pods/exec` and the like on a
  controller pod, creating `serviceaccounts/token`, reading Secrets (token
  Secrets), impersonating a service account. The list is illustrative, not
  complete: the rule is that the namespace belongs to administrators, and the
  policy cannot enforce who holds rights in it, so it is a prerequisite of the
  deployment. The same goes for updating the `OpenStack` CR there, which is how
  the mode is changed (see "Why the `OpenStack` CR is guarded on create only").
* **The workload service accounts belong in the control plane namespace.** These
  are the `<service>-<name>` accounts (for example `cinder-<name>`) that the
  operators mint in the namespace of a CR, bound through a Role to an elevated
  SCC, and that the service pods run with. They are not the operators' own
  service accounts, which live in the operator namespace. A *user namespace*,
  here any namespace that is neither the control plane namespace nor the
  operator namespace (typically the project of a non-admin user), should not
  hold them. The policy stops new ones from being created in a user namespace,
  by stopping new CRs there. It does not remove accounts that already exist (see
  Existing exposure).

Closing the remaining gap in the control plane namespace would need a control
on pods that use these service accounts. That is possible but expensive: pods
are created by the workload controllers (the requester is a controller service
account, not a person), and a policy on pods runs on a hot path with
`failurePolicy: Fail`. It is listed as a possible later hardening, not as part of
this change.

### Existing exposure

The policy only stops new CRs and spec changes. A cluster where someone already
created CRs in a user namespace keeps the ServiceAccounts and Roles the
operators minted there, and it keeps reconciling them: the operators pass the
policy, so an existing `OpenStackControlPlane` in a user namespace still makes
openstack-operator create the service CRs, and the service operators still mint
the Roles. A service CR can also exist without a ctlplane parent, because it was
created directly. Deleting only a Role, a service account or a child CR is
therefore undone, and a CR that has not been reconciled yet has not minted its
Role. The cleanup has to start from the CRs, not from the Roles, and from the
top.

After upgrading, an admin should:

1. make sure the policy mode is `enforce` before the final scan and the cleanup.
   In `warn` (or `off`) new CRs are still accepted, so a CR created after the
   scan would be reconciled and mint elevated RBAC again. A rollout may start in
   `warn` to see who is affected, but the cleanup is only complete when it runs
   with `enforce` active, followed by a last scan that finds nothing new;
2. list every CR of every guarded API group (the groups the policy lists) in
   each namespace that is not the control plane namespace, not only the ones
   that mint RBAC: the `OpenStackControlPlane` CRs, the service CRs (`cinders`,
   `glances`, `horizons`, ... including the sub-CRs) that exist without a ctlplane
   parent, and all the other guarded CRs such as the dataplane CRs
   (`OpenStackDataPlaneNodeSet`, `OpenStackDataPlaneDeployment`, ...),
   `OpenStackVersion` and `OpenStackClient`. A CR that has not been reconciled
   yet has no Role, so this does not depend on Roles existing. Also list the
   `OpenStack` CRs (`oc get openstack -A`): one that exists outside the operator
   namespace, for example created before the update, is deleted by the updated
   init controller at its first reconcile without its mode being read, whatever
   the policy mode is; check that none is left;
3. confirm for each that it is not a legitimate deployment (a control plane in a
   custom namespace looks the same);
4. delete the `OpenStackControlPlane` CRs first and wait until the service CRs
   they own are gone, then delete the remaining service CRs, a parent before its
   sub-CRs (for example `Cinder` before `CinderVolume`), so that nothing
   recreates a child, and then the other guarded CRs that are not legitimate
   (the dataplane CRs can run Ansible and SSH against nodes);
5. last, remove what is left: Roles named `<service>-<name>-role` that grant
   `use` on the privileged, `hostmount-anyuid` (horizon) or `anyuid` SCC, and
   the service accounts bound to them.

A detection command or script would be a useful follow-up; it is not part of
this change.

## Design

### The policy

A `ValidatingAdmissionPolicy` and its binding, rendered by the openstack-operator
init controller from `bindata/operator/` on every reconcile (the same way the
webhook definitions are). The rule:

> A resource of an openstack-k8s-operators API group may be created, or have its
> `.spec` changed, only by a trusted requester: a service account of the
> operator namespace, a user who holds the trusted requester permission (next
> section) in the namespace, or a user who may `use` the `privileged` SCC in that
> namespace. The one exception is the `OpenStack` CR of the init controller,
> which is only guarded when it is created (see "Why the `OpenStack` CR is
> guarded on create only").

```yaml
matchConstraints:
  resourceRules:
  - apiGroups: [<every openstack.org group shipped in bindata/crds>]
    apiVersions: ['*']
    operations: [CREATE, UPDATE]
    resources: ['*']
  # the OpenStack CR of the init controller: create only, see below
  - apiGroups: [operator.openstack.org]
    apiVersions: ['*']
    operations: [CREATE]
    resources: ['*']
# an UPDATE is only evaluated when .spec changes; metadata-only updates
# (labels, finalizers, owner references) are not
matchConditions:
- name: create-or-spec-change
  expression: >-
    request.operation == 'CREATE' ||
    has(object.spec) != has(oldObject.spec) ||
    (has(object.spec) && object.spec != oldObject.spec)
variables:
# cluster scoped objects have no namespace field
- name: ns
  expression: "has(object.metadata.namespace) ? object.metadata.namespace : ''"
validations:
- expression: >-
    (request.userInfo.username.startsWith('system:serviceaccount:<operator ns>:') &&
     request.userInfo.username.endsWith('-operator-controller-manager')) ||
    authorizer.group('operator.openstack.org').resource('trusted-requesters')
      .namespace(variables.ns).check('create').allowed() ||
    authorizer.group('security.openshift.io').resource('securitycontextconstraints')
      .namespace(variables.ns).name('privileged').check('use').allowed()
```

* The group list is generated by `hack/sync-bindata.sh` from the CRDs in
  `bindata/crds` (the same step also generates the trusted requester role), so a
  new API group is guarded by default and nobody has to remember to add it.
  `resources: ['*']` covers every kind of a group, including sub-CRs and kinds
  added later.
* The operator service accounts all live in the operator namespace
  (`openstack-operators`), including the ones the service operators use to create
  their child CRs. They are named `<name>-operator-controller-manager`
  (`openstack-operator-controller-manager` for openstack-operator), so the
  policy requires both the namespace prefix and that suffix. A prefix alone would
  also trust `default`, `builder`, `deployer` and every other account of the
  namespace, whose tokens are easy to get (a pod's mounted token, for example).
  The init controller's own account (`openstack-operator-controller-init`)
  creates no guarded CR and is deliberately not trusted.
* `authorizer` asks the API server whether the requester holds a permission. The
  privileged SCC check follows the rule Kubernetes uses to stop RBAC escalation:
  you can only hand out what you hold. Cluster admins pass, users with `edit`
  do not.

### Trusted requester role

openstack-operator ships a ClusterRole in its OLM bundle, named
`trusted-requester` (`openstack-operator-trusted-requester` after the name
prefix `config/rbac` adds), with two kinds of rules:

* `create` on the virtual resource `trusted-requesters` in the API group
  `operator.openstack.org`. The resource does not exist; it is only a permission
  the policy asks the API server about, the same way it asks about the SCC.
* `get`, `list`, `watch`, `create`, `update`, `patch` and `delete` on the
  resources of the same API groups the policy guards.

The role is a bundle manifest next to the per CRD admin, editor and viewer roles
in `config/rbac`, so OLM installs it with its own permissions. The operator
service account never creates it and needs neither `escalate` nor the
permissions it grants. It must not carry the OLM aggregation labels, or it would
flow into the default `admin` and `edit` roles again. Its rules cover the same
groups as the policy, so `hack/sync-bindata.sh` generates the file into
`config/rbac` from the CRDs in `bindata/crds`, the same step that generates the
policy's group list. The policy and its binding stay in `bindata/operator/`,
applied by the init controller, because they need the operator namespace at
render time. The policy only asks the API server about the permission, so it does
not matter who created the role.

An admin binds it with an ordinary RoleBinding, in the namespace that holds the
control plane, to a user, group or service account (CI, for example). Binding
it with a ClusterRoleBinding makes the user trusted in every namespace, which
should be avoided.

* One binding gives both the right to touch the CRs and the admission trust,
  so the role does not depend on the OLM aggregation. Once the OLMConfig opt-in
  turns the aggregation off, nobody gets access to these CRs implicitly any
  more, and this role is the supported way to grant it.
* It is standard RBAC: scoped to a namespace, auditable with
  `oc auth can-i create trusted-requesters.operator.openstack.org -n <ns> --as <user>`,
  and no setting has to be configured in the operator. Cluster-admin holds it
  through its wildcard. The default `admin` and `edit` roles do not.
* Holding it is equivalent in power to being allowed to use the privileged SCC:
  a holder can create a ctlplane that mints privileged service accounts. It
  must only be given to people trusted with node access.

#### Granting the role

An admin gives someone the role with a RoleBinding in the namespace where that
person manages the CRs (normally the control plane namespace, `openstack` here).
The permission is checked in the namespace of the object, so a binding in one
namespace does not trust the user in another one.

```bash
# a user
oc create rolebinding alice-trusted-requester -n openstack \
  --clusterrole=openstack-operator-trusted-requester --user=alice

# a group (preferred: manage the members in the identity provider)
oc create rolebinding openstack-admins-trusted-requester -n openstack \
  --clusterrole=openstack-operator-trusted-requester --group=openstack-admins

# a service account, for example for CI
oc create rolebinding ci-trusted-requester -n openstack \
  --clusterrole=openstack-operator-trusted-requester \
  --serviceaccount=ci-namespace:ci-robot
```

Check it and list who holds it:

```bash
oc auth can-i create trusted-requesters.operator.openstack.org -n openstack --as alice
oc get rolebinding -A -o wide | grep openstack-operator-trusted-requester
```

Remove it with `oc delete rolebinding <name> -n openstack`. Do not use
`oc adm policy add-cluster-role-to-user` or a ClusterRoleBinding: it would make
the user trusted in every namespace, including user namespaces. The role already
carries the rights on the CRs themselves, so no other RBAC is needed to create or
edit them.

This is also the break-glass for a user the policy blocks: bind the role to
them.

### Mode switch

The policy has a mode, set with an optional field on the `OpenStack` CR (the CR
of `operator.openstack.org` that drives the init controller), `spec.crCreationPolicy`:

| Mode | Effect |
| --- | --- |
| `enforce` | the binding uses `validationActions: [Deny]` |
| `warn` | the binding uses `[Warn, Audit]`: the request goes through, the user gets a warning and the API server audit log records the violation |
| `off` | the init controller deletes the policy and its binding; the trusted requester role stays |

* **Default:** `enforce`, on `main` and on `18-stable`. Because `off` and `warn`
  exist, an admin whose workflow breaks after an update has an immediate way out
  without waiting for a fix release, and the fix is active on every cluster that
  does not opt out. Defaulting `18-stable` to `warn` is the more cautious
  alternative; to be agreed in the review.
* **Why:** a policy with `failurePolicy: Fail` that is wrong would otherwise have
  no off switch (the operator re-applies it), and a first release needs a way to
  see who is affected before it denies. The mode replaces the earlier idea of
  editing the template and regenerating to move to `[Warn, Audit]`.
* **Break-glass for a wrong policy:** set the field to `off` on the `OpenStack`
  CR, for example with `oc patch`. The init controller removes the policy on its
  next reconcile. The policy does not evaluate updates of the `OpenStack` CR (it
  guards that group on create only), so even a wrong policy cannot block this
  patch. The procedure has to be verified on a cluster.
* **Status:** the condition `CRCreationPolicyReady` on the `OpenStack` CR shows
  what the init controller did:

  | Condition | Meaning |
  | --- | --- |
  | True, message names the mode | the policy and binding are applied (`enforce`, `warn`) |
  | True, "removed" | the mode is `off` and the policy and binding are removed |
  | False, reason `PolicyAPINotServed` | the cluster does not serve the VAP API (see below), the policy was skipped |
  | False, reason `Error` | applying or deleting the policy failed |

  The condition is informational: it is not part of the overall `Ready`
  condition, so a deliberately removed or skipped policy does not make a healthy
  operator not Ready. A failed apply is also reported by the existing
  `OpenStackOperatorReady` condition.
* **Without the VAP API** (Kubernetes before 1.30): the init controller logs it
  and skips only the policy and its binding, in the apply and in the `off`
  delete, and goes on applying the operator Deployments and webhooks. **The
  cluster is then unprotected**: there is only a log line and the Info condition
  above. Other errors still fail the reconcile. The watch is only registered when
  the API is served at startup, so the operator has to be restarted after the
  cluster is upgraded to 1.30.
* **A failing policy apply does not block the rest:** an error applying or
  deleting the policy or its binding (other than the missing API) is recorded,
  the operator Deployments and webhooks are still applied, and the error is
  returned at the end of the reconcile and shown in the condition (with a short
  message, truncated to 256 characters, not a dump of the object). Without this, a bad policy would block the
  operator rollout of the very update that delivers it. An error on any other
  object still stops the reconcile. If the reconcile fails before the policy
  step, the condition is reset to Unknown, so it never shows a stale value.
* **API change:** the field is optional, so an existing `OpenStack` CR is valid
  as is, but it is a CRD change, which the `18-stable` backport carries too.

### Watching the policy

The policy and its binding are cluster scoped and have no owner reference, so the
init controller does not see them change by default. It watches them by name and
enqueues the `OpenStack` CR, so that:

* a policy edited or deleted by hand is put back immediately in `warn` and
  `enforce`, instead of at the next unrelated reconcile
* a policy someone creates by hand while the mode is `off` is removed again

The watch is only acceptable because of the switch: restoring the policy
immediately would otherwise make it impossible to disable. It needs `list` and
`watch` (and `delete` for `off`) on the policy objects in addition to the verbs
the apply needs.

### CREATE and UPDATE

* CREATE is evaluated for every guarded resource.
* UPDATE is evaluated only when `.spec` changes (`matchConditions`). A container
  image in the spec ends up in a privileged pod, so editing an existing CR is
  the same hole as creating one. Finalizer and owner reference updates are not
  evaluated, so garbage collection and operators removing finalizers are
  unaffected. Status and other subresources are not matched.
* Rollout uses the mode switch: `warn` for a release (or a period) to see who
  would be affected, and `enforce` afterwards.

### Why the `OpenStack` CR is guarded on create only

The `OpenStack` CR of `operator.openstack.org` drives the init controller and
holds the mode (`spec.crCreationPolicy`). It is the one group the policy guards
for CREATE but not for UPDATE, on purpose:

* **Why create is guarded.** The CR is owned by the CSV, so a namespace editor
  can create one anywhere. The init controller's singleton check lists the
  `OpenStack` CRs of all namespaces and compares only the **name** of the oldest
  one, so an untrusted CR named like the real one, in another namespace, would
  be reconciled and its mode applied (the init controller is hardened against
  that, see the last point). If untrusted users cannot create an `OpenStack`
  CR, no such instance appears in the first place.
* **Why update is not guarded.** The only instance that can be updated is the
  one in the operator namespace, and updating it is how the break-glass works:
  `spec.crCreationPolicy: off` removes the policy. If the policy also evaluated
  that update, a wrong policy, or one that fails evaluation under
  `failurePolicy: Fail`, would reject its own off switch, and the controller
  restores a policy that is deleted by hand, so there would be no way out
  without a second switch.
* **Why that does not open a hole.** Updating that CR requires update rights on
  `openstacks` in the operator namespace, which is an administrative namespace
  (see Scope and assumptions). Whoever has them is an administrator, and
  already controls the operators through the same CR (`spec.operatorOverrides`
  sets the replicas, resources and tolerations of every operator, so it can stop
  them). A user without rights there cannot update the CR, and cannot create one
  in another namespace to set the mode, because creating is guarded. So guarding
  update would add no protection and would remove the recovery path.
* **The init controller does not trust an instance outside its namespace.**
  Admission alone is not enough: an `OpenStack` CR created while the policy was
  not enforcing (before the update, or in `warn` or `off`) could be edited
  later, because updates are not guarded. So the controller knows its own
  namespace (the operator namespace) and, before it adds a finalizer, applies
  anything or reads the mode, deletes any `OpenStack` CR outside it (removing its
  own finalizer if one is already there). Only the instance in the operator
  namespace sets the mode. The namespace comes from the `OPERATOR_NAMESPACE`
  environment variable of the init deployment (the downward API
  `metadata.namespace`), falling back to the pod's service account namespace
  file. If the controller cannot determine it (for example a local
  `make run-operator`), it falls back to comparing namespace and name of the
  oldest instance, which does not protect a lone instance in another namespace.

### Why the ctlplane and the top level CRs are not special

The CRs are not guarded for being top level or for being service CRs, but
because a CR can cause something elevated: the ctlplane creates the service CRs
and so privileged service accounts, `OpenStackVersion` sets the images of every
service, the dataplane CRs run Ansible and SSH against nodes, and the service CRs
run user supplied images with elevated SCCs. A guard on the service CRs alone
does not help, because openstack-operator creates them as its own service
account, which passes the policy. Guarding everything the same way removes the
question for each new CR.

## Backward compatibility and backport

* Existing CRs are not touched. Only CREATE and spec changes are evaluated.
* openstack-operator and the service operator service accounts pass the policy.
* **Who is not affected:** the operators (openstack-operator and the service
  operators) and every cluster-admin, including the default `kubeadmin`. A
  cluster-admin passes both checks without the trusted requester role: its
  wildcard rule matches the `trusted-requesters` permission and it may use the
  privileged SCC. Verified in envtest for a user bound to `cluster-admin`.
* **Who is affected:** everyone else who creates or changes these CRs, for
  example a namespace admin applying a NetConfig. This is not limited to
  creating new CRs. After the upgrade, a non-cluster-admin also cannot change
  the `.spec` of an existing CR, for instance editing the ctlplane to scale a
  service or applying a changed NetConfig, until an admin binds the trusted
  requester role to them. Existing deployments keep running and are reconciled
  as before; what stops working is the day-2 change by those users. This is a
  deliberate behavior change and needs a release note, and the first release can
  use `validationActions: [Warn, Audit]` to show who is affected before it
  enforces.
* `18-stable` has the same mechanism (`bindata/operator` is rendered and applied
  by the init controller) and the same set of operators that mint `privileged`,
  so the change cherry-picks. Expect a conflict in the generated
  `config/rbac/role.yaml`. `anyuid`, which kolla needs, is not restricted by
  the policy; the policy only restricts who creates the CRs.
* `ValidatingAdmissionPolicy` is stable from Kubernetes 1.30 (OCP 4.17). The
  oldest supported OCP release must be checked for each branch.
* The init controller needs RBAC to get, list, watch, create, update and delete
  `validatingadmissionpolicies` and `validatingadmissionpolicybindings` (the
  watch and the `off` mode need the last three). The trusted requester ClusterRole ships in
  the OLM bundle, so the operator does not create it.

## Alternatives considered

| Option | Why not |
| --- | --- |
| Check in `lib-common` `ReconcileRbac` | It never sees the requester. |
| Webhook in every service operator | Webhooks are not enabled in the service operators; it means certificates, webhook configs and wiring in about 20 operators. |
| Namespace gate (only allow the control plane namespace) | The ctlplane may live in any namespace. A fixed namespace breaks custom namespaces; deriving the list needs a new watch and has a race for a new ctlplane. |
| Guard only what is dangerous, with an exempt list or CRD labels | More precise, but needs a list or a label in every owning repo (and its `18-stable` branches) and fails open when a CRD is missed. |
| A configured trusted group name | Needs an operator setting and says nothing about which namespace; the RBAC check does the same job with a standard RoleBinding. |
| OLMv1 | Not an upgrade path for existing OLMv0 installs and not verified to support how RHOSO is packaged. |
| Reconcile time check in the operators | Cannot identify the creator (`ownerReferences` and `managedFields` can be set by the requester). |

## Testing

* envtest in `internal/operator/bindata`: apply the real policy to an API server
  and check that a non-admin user is rejected for a CRD of a guarded group, for an
  unnamed sub-CR kind and for a spec change, that an operator-namespace service
  account and a user allowed to use the privileged SCC pass, and that
  metadata-only updates are not evaluated.
* The same envtest for the trusted requester role: a user with a RoleBinding to
  it in a namespace can create and change the guarded CRs there and not in
  another namespace, and namespace `edit` and `admin` users cannot. The check
  was tried in a throwaway envtest (Kubernetes 1.33) with a policy that asks the
  authorizer for `create` on `trusted-requesters.operator.openstack.org`:
  allowed for a user bound to the role in the same namespace, denied in another
  namespace, denied for users bound to the built-in `edit` and `admin` roles and
  for a user without a binding, and allowed for a `cluster-admin`. The committed
  test covers the same cases.
* A check that every API group the CSV of openstack-operator owns is in the
  guarded list (for `operator.openstack.org` in the create-only rule), so a top
  level group cannot be left out.
* Tests that a non-admin user cannot create an `OpenStack` CR while a
  cluster-admin, a trusted requester and a controller service account can, and
  that a spec update of an existing `OpenStack` CR is not evaluated by the
  policy (by design: it is the break-glass), while the same change on a guarded
  service CR is rejected; that a controller service account of the operator
  namespace passes while `default` and other accounts of that namespace do not;
  and that a failing policy apply still applies the other operator manifests.
* Tests of the init controller: an `OpenStack` CR outside the operator namespace
  (also one that already has the finalizer, and one with
  `spec.crCreationPolicy: off`) is deleted without its mode being read, the
  policy stays in place, and the instance in the operator namespace is applied;
  the fallback without a known namespace rejects a same-named instance in
  another namespace.
* A check that the generated policy, role and kustomization match the committed
  files: the `crd-sync-check` workflow fails on a diff after `make bindata`, and a
  Go test compares the committed policy with the template and the groups of
  `bindata/crds`, and asserts `failurePolicy: Fail` and the binding's actions.

## Risks and open questions

* Non-admins who create these CRs directly are rejected, including for CRs that
  do not involve elevated pods (NetConfig, the test CRs). The role is the way
  out, and the release note must say so.
* The trusted requester role is as powerful as the privileged SCC, so a wide
  binding (for example a ClusterRoleBinding to a large group) defeats the
  policy.
* The operator namespace is trusted as described in Scope and assumptions: a
  token, a token Secret, a pod or an impersonation of a controller service
  account there passes the policy. The suffix match narrows this to the
  controller accounts but does not remove it.
* Someone with update rights on the `OpenStack` CR in the operator namespace can
  switch the policy off or scale the operators down. An `OpenStack` CR anywhere
  else is deleted by the init controller before it is applied. The policy does not guard
  updates of that CR on purpose (see "Why the `OpenStack` CR is guarded on
  create only"); the protection is the operator namespace being administrative.
* A user who can create pods in the control plane namespace can use the service
  accounts that already exist there (see Scope and assumptions). The design
  relies on that namespace being administrative.
* RBAC minted before the fix in user namespaces is not removed (see Existing
  exposure).
* The policy and its bindings are cluster scoped, have no owner reference and
  are not removed when openstack-operator is uninstalled.
* CI flows (Prow, ci-framework) must create the CRs as cluster-admin or with the
  trusted requester role bound.
* `make bundle` with the new files and the behavior on a real OpenShift cluster
  are not verified yet.
* The mode field is an API change (see Mode switch), and a default of `enforce`
  on `18-stable` means non-cluster-admins who create or edit these CRs are
  rejected right after the update until an admin sets `warn` or `off` or binds
  the trusted requester role. The release note has to say so.
* Whether the CRDs of groups that are not services (`topology`, `instanceha`,
  `baremetal`, the infrastructure kinds) should be guarded as well. By the single
  rule they are, because they are shipped in `bindata/crds`.

## Status

The first version, with a hand maintained list of groups in a static file, is
https://github.com/openstack-k8s-operators/openstack-operator/pull/2283. The
generated group list, the bundle shipped trusted requester role and guarding of
all groups described here are being prepared as a follow-up to that PR and are
not merged yet.
