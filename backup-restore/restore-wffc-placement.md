# Restoring Volumes on WaitForFirstConsumer Storage

This page explains how to restore PVCs whose StorageClass uses
`volumeBindingMode: WaitForFirstConsumer` (for example LVMS/topolvm, or
topology-aware CSI drivers) when the PVCs are restored before the workloads.

## Why this is needed

Velero's Data Mover needs a node before it can download the volume data, but
the workloads that would normally select that node are restored only in a
later step. Since Velero v1.17 (OADP 1.6, which ships Velero 1.18 on
OCP 4.22+), the `volume.kubernetes.io/selected-node` annotation is always
removed from restored PVCs, so the target PVC carries no node hint and the
restore waits for a consumer that does not exist yet. On OADP 1.5 (Velero
1.16 on OCP 4.19–4.21), Velero preserves `selected-node` only when restoring
to the same cluster with identical node names; cross-cluster restores with
different node names hit the same wait.

The OpenStack HA services (Galera, RabbitMQ, ...) run with required pod
anti-affinity. A volume restored to an arbitrary node can therefore collide
with another replica, leaving a pod permanently unschedulable even though the
restore reports success. The volume must return to the node it was bound to
in the backup: that placement satisfied the workload's constraints at backup
time, and it preserves the StatefulSet ordinal-to-node mapping.

Do not use `restorePVC.ignoreDelayBinding` to work around the wait. It
provisions each volume on an arbitrary node, which is exactly what breaks
these workloads.

## Pin each PVC to its original node

First make sure the delay-binding bypass is off in the
`DataProtectionApplication` (DPA), so the Data Mover follows the node that
the scheduler selects. If it was enabled, disable it and wait for the OADP
operator to roll out the updated `node-agent` DaemonSet before creating any
placeholder:

```bash
set -euo pipefail
DPA=$(oc get dataprotectionapplication -n openshift-adp \
  -o jsonpath='{.items[0].metadata.name}')

CURRENT=$(oc get dataprotectionapplication "${DPA}" -n openshift-adp \
  -o jsonpath='{.spec.configuration.nodeAgent.restorePVC.ignoreDelayBinding}')

if [ "${CURRENT}" = "true" ]; then
  DS_GEN=$(oc get daemonset node-agent -n openshift-adp \
    -o jsonpath='{.metadata.generation}')

  oc patch dataprotectionapplication "${DPA}" -n openshift-adp --type merge -p \
    '{"spec":{"configuration":{"nodeAgent":{"restorePVC":{"ignoreDelayBinding":false}}}}}'

  # Wait for the DPA controller to update the node-agent DaemonSet before
  # calling `rollout status`, otherwise it can match the pre-patch rollout.
  DEADLINE=$((SECONDS + 120))
  until [ "$(oc get daemonset node-agent -n openshift-adp \
            -o jsonpath='{.metadata.generation}')" != "${DS_GEN}" ]; do
    if [ "${SECONDS}" -ge "${DEADLINE}" ]; then
      echo "ERROR: timed out waiting for daemonset/node-agent to update" >&2
      exit 1
    fi
    sleep 5
  done
  oc rollout status daemonset/node-agent -n openshift-adp --timeout=5m
fi

oc get dataprotectionapplication "${DPA}" -n openshift-adp \
  -o jsonpath='{.spec.configuration.nodeAgent.restorePVC.ignoreDelayBinding}'; echo
# Expected: false (or empty if unset)
```

Create one placeholder Deployment per `WaitForFirstConsumer` PVC in the
namespace being restored, pinned to the node the PVC was bound to in the
backup. The scheduler sets `selected-node` from the placeholder and the Data
Mover restores the volume to that node.

```bash
set -euo pipefail
PVC_BACKUP="openstack-backup-pvcs-<backup-timestamp>"
NAMESPACE=openstack    # namespace being restored
WORKDIR=$(mktemp -d /tmp/restore-backup.XXXXXX)
VELERO_POD=$(oc get pods -n openshift-adp -l deploy=velero \
  --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}')
trap 'rm -rf "$WORKDIR"; oc exec -n openshift-adp "$VELERO_POD" -- rm -f /tmp/backup.tar.gz 2>/dev/null || true' EXIT

# Ensure the target namespace exists before creating placeholder Deployments.
oc get namespace "${NAMESPACE}" >/dev/null 2>&1 || oc create namespace "${NAMESPACE}"

# Backup metadata contains resource manifests only, no volume data.
# Use a fresh pod-side path on every run: Velero refuses to overwrite an
# existing archive and the copy would silently reuse the previous backup.
oc exec -n openshift-adp "$VELERO_POD" -- rm -f /tmp/backup.tar.gz
oc exec -n openshift-adp "$VELERO_POD" -- \
  /velero backup download "$PVC_BACKUP" --insecure-skip-tls-verify -o /tmp/backup.tar.gz
oc exec -n openshift-adp "$VELERO_POD" -- cat /tmp/backup.tar.gz > "$WORKDIR/backup.tar.gz"
tar xzf "$WORKDIR/backup.tar.gz" -C "$WORKDIR"

for f in "$WORKDIR"/resources/persistentvolumes/cluster/*.json; do
  [ -f "$f" ] || continue
  pvc=$(jq -r '.spec.claimRef.name // empty' "$f")
  ns=$(jq -r '.spec.claimRef.namespace // empty' "$f")
  [ -n "$pvc" ] && [ "$ns" = "${NAMESPACE}" ] || continue

  # Pinning is a no-op for Immediate classes; only WaitForFirstConsumer PVCs
  # need a placeholder. Prefer the PVC's own StorageClass, falling back to the
  # PV's.
  pvc_manifest="$WORKDIR/resources/persistentvolumeclaims/${ns}/${pvc}.json"
  sc=$(jq -r '.spec.storageClassName // empty' "$pvc_manifest" 2>/dev/null || true)
  [ -n "$sc" ] || sc=$(jq -r '.spec.storageClassName // empty' "$f")
  [ -n "$sc" ] || { echo "ERROR: no StorageClass for ${ns}/${pvc}" >&2; exit 1; }
  binding=$(oc get storageclass "$sc" -o jsonpath='{.volumeBindingMode}') \
    || { echo "ERROR: failed to look up StorageClass '${sc}' for ${ns}/${pvc}" >&2; exit 1; }
  [ "${binding:-Immediate}" = "WaitForFirstConsumer" ] || continue

  # The node must be a real node in this cluster and a hostname, not a zone or
  # another topology value: a bad nodeSelector leaves the PVC Pending.
  node=$(jq -r '
    .spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[]
    | select(.key | contains("topolvm")) | .values[0] // empty
  ' "$f" 2>/dev/null || true)
  if [ -z "$node" ] || ! oc get node "$node" >/dev/null 2>&1; then
    echo "ERROR: ${ns}/${pvc} uses WaitForFirstConsumer storage but its node" >&2
    echo "       cannot be resolved to a node in this cluster (got '${node}')." >&2
    exit 1
  fi

  # A PVC name can exceed the 63-character label-value limit, so use a short
  # hash for the object name and the pvc-id label.
  pvc_id=$(printf '%s' "$pvc" | sha256sum | cut -c1-16)
  cat <<EOF | oc apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pvc-pin-${pvc_id}
  namespace: ${ns}
  labels:
    app: pvc-pin
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: pvc-pin
      pvc-id: ${pvc_id}
  template:
    metadata:
      labels:
        app: pvc-pin
        pvc-id: ${pvc_id}
    spec:
      nodeSelector:
        kubernetes.io/hostname: ${node}
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: pause
        image: registry.k8s.io/pause:3.9
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: ${pvc}
EOF
done
```

`--insecure-skip-tls-verify` matches the self-signed MinIO route used by the
OADP setup in this guide. If the backup location has a trusted CA, drop the flag
so the metadata download is verified.

The placeholder pods stay `Pending` until the PVCs exist. Run the PVC restore
step, then delete the placeholders:

```bash
oc delete deployment -n "${NAMESPACE}" -l app=pvc-pin
```

Notes:

- Use `nodeSelector`, not `nodeName`. `nodeName` bypasses the scheduler and
  the `selected-node` annotation is never set.
- The placeholder name and `pvc-id` label use a short hash of the PVC name,
  because a PVC name can exceed the 63-character label-value limit and the
  prefixed Deployment name can exceed the 253-character object-name limit.
- The `contains("topolvm")` expression extracts the node for LVMS/topolvm.
  For another CSI driver, select the expression that yields the node
  hostname, not a zone or rack: `kubernetes.io/hostname` is the fallback.
  The script stops if a `WaitForFirstConsumer` PVC has no node or the node is
  not present in this cluster.
- If the source cluster is still reachable, the PVC-to-node mapping can be
  read from it directly instead of downloading the backup metadata.
- The procedure covers the namespace being restored (`NAMESPACE`, `openstack`
  by default). PVCs in other namespaces are not pinned; change `NAMESPACE` if
  the restore includes a different one.
- Restoring to a different cluster: `${node}` is a source-cluster hostname. If
  the target nodes have different names, map each source node to a distinct
  target node (replicas of the same service must stay on different nodes) and
  substitute the target name before applying. Validate the mapping first: an
  unmatched `nodeSelector` leaves the placeholder and its PVC `Pending`.

## Why not just let the control plane start?

Letting the real workload pods consume the unbound PVCs gives the same
topology-correct placement, without placeholders: the scheduler applies the
workload's anti-affinity, topology spread and node selectors, sets
`selected-node`, and the Data Mover downloads to that node. The restored PVC
carries a `velero.io/dynamic-pv-restore` selector, so the CSI provisioner
refuses to create an empty volume for it; the PVC binds only to the PV the
Data Mover creates.

It is not a drop-in change to the procedure above, for four reasons:

1. The PVC `Restore` does not complete: it stays in
   `WaitingForPluginOperations` until the workloads exist. The PVC restore has
   to be pipelined with the resource restores instead of being waited on
   first, which inverts the documented order.
2. The control plane must not be restored before every expected PVC object
   exists. Otherwise the StatefulSet controller creates empty PVCs from
   `volumeClaimTemplates`, and Velero skips the existing PVC ("PVC already
   exists. Skip restore this PVC."), silently losing that volume's data.
3. Each DataDownload waits for a consumer for `nodeAgent.dataMoverPrepareTimeout`
   (default 30m). PVCs whose consumers start later — Glance after the full
   deployment is resumed, gated or disabled services, `extraMounts` PVCs that
   no pod mounts — time out and the restore ends `PartiallyFailed`.
4. Infrastructure pods sit `Pending` while their volumes download, so the
   database, RabbitMQ and OVN operators report not-ready and retry. It
   converges, but more slowly and noisily than restoring the data first.

Use the pinning procedure above for a one-shot runbook. The pipelined
approach needs its own orchestration, a check that all PVCs exist before the
control plane restore, and a `dataMoverPrepareTimeout` sized for the slowest
consumer.

## Do not use the selected-node ConfigMap

The `velero.io/change-pvc-node-selector` ConfigMap was deprecated in
Velero 1.15 (OADP 1.5), removed in Velero 1.18 (OADP 1.6), and is not
supported for Data Mover restores. Restoring the annotation early can make
the target PVC bind before the Data Mover runs.
