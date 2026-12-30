---
title: Day-2 Operations on a DC-DR Milvus
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-day-2-operations
    name: Day-2 Operations
    parent: milvus-distributed
    weight: 65
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Day-2 Operations on a DC-DR Milvus

The MilvusOpsRequests of a single-cluster Milvus work on a DC-DR Milvus too, with the same YAML. The pods run in the data centers, so some requests roll them in a different order, and some are refused before anything changes. This page shows what is different, with an example of each request on `milvus-dcdr`.

> **Note:** YAML files used in this tutorial are stored in [docs/guides/milvus/distributed/day-2-operations/yamls](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls) directory of [kubedb/docs](https://github.com/kubedb/docs) repository.

## Before You Begin

- Provision `milvus-dcdr` as in [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md).
- Run one request at a time, and only when the database is `Ready`, `Steady` and `protected` (see [Switchover and failover](/docs/guides/milvus/distributed/switchover-failover/index.md)).
- `spec.timeout` limits how long one step may take without progress, not the whole request. Without it the limit is 20 minutes, and 30 minutes for HorizontalScaling.

## At a glance

| Ops request | On DC-DR | What is different |
|---|---|---|
| [Restart](#restart) | Works differently | Every CDC first, then the standby data center, the active one last. |
| [Reconfigure](#reconfigure) | Works differently | Restarts in the order of Restart. Settings that DC-DR depends on are refused. |
| [VerticalScaling](#verticalscaling) | Works differently | Mode `Restart` only. |
| [HorizontalScaling](#horizontalscaling) | Works differently | The same pod count in both data centers. |
| [RotateAuth](#rotateauth) | Works differently | The password changes without a restart. |
| [ReconfigureTLS](#reconfiguretls) | Partly | Only certificate rotation. |
| [UpdateVersion](#updateversion) | Works differently | Patch versions only, no downgrade. |
| [VolumeExpansion](#volumeexpansion) | Works differently | Mode `Online` only. |
| StorageMigration | Refused | Not supported on DC-DR. |

> **Note:** Do not create a `MilvusAutoscaler` for a DC-DR Milvus. Autoscaling is not supported there yet, and KubeDB does not stop you from creating one.

A request that a DC-DR Milvus cannot run fails before anything is paused or restarted, and its `Failed` condition says why.

A request also fails ("steps aside") when a switchover or a failover starts, so it never delays the move. Apply it again under a new name once the database is `Steady`.

## Restart

A `Restart` restarts every pod, one at a time:

1. the CDC pod of each data center;
2. the Milvus pods of the standby data center;
3. the Milvus pods of the active data center.

Before each pod, its data center must be healthy, and before a pod of the active data center the standby must be able to take over. A pod that does not come back stops the request there.

> **Note:** A role with one replica stops while its pod restarts. On the active data center that interrupts the clients. Run two or more replicas of `proxy`, `querynode` and `streamingnode` to avoid it, or make the standby active first with a switchover.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-restart
  namespace: demo
spec:
  type: Restart
  databaseRef:
    name: milvus-dcdr
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/restart.yaml
```

Follow the steps in the conditions:

```bash
kubectl --kubeconfig $HUB -n demo get milvusopsrequest milvus-dcdr-restart -o jsonpath='{range .status.conditions[*]}{.lastTransitionTime} {.type} {.status} {.message}{"\n"}{end}'
```

## Reconfigure

The new configuration reaches both data centers first. Then the pods restart in the order of [Restart](#restart). With `spec.configuration.restart: "false"` no pod restarts, and each pod uses the new configuration from its next restart.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-reconfigure
  namespace: demo
spec:
  type: Reconfigure
  databaseRef:
    name: milvus-dcdr
  configuration:
    applyConfig:
      milvus.yaml: |
        queryNode:
          gracefulTime: 500
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/reconfigure.yaml
```

KubeDB owns these settings of `milvus.yaml` on a DC-DR Milvus. A request that sets one of them is refused, because it could stop the replication or open a data center for writes that must stay closed:

- the sections `etcd`, `minio`, `tls` and `internaltls`;
- `msgChannel.chanNamePrefix.cluster`, `rootCoord.dmlChannelNum`, `dataCoord.import.enableL0Import`;
- `quotaAndLimits.enabled`, `quotaAndLimits.limitWriting.forceDeny`;
- `mq.type`, `woodpecker.storage.type`;
- `common.security.authorizationEnabled`, `common.security.tlsMode`, `common.security.internaltlsEnabled`;
- `proxy.port`, `proxy.internalPort`, `proxy.http.enabled`, `proxy.http.port`.

## VerticalScaling

Both data centers get the same resources. Only the pods of the changed roles restart. Mode `InPlace` is refused.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-vscale
  namespace: demo
spec:
  type: VerticalScaling
  databaseRef:
    name: milvus-dcdr
  verticalScaling:
    mode: Restart
    querynode:
      resources:
        requests:
          cpu: "1"
          memory: 2Gi
        limits:
          memory: 2Gi
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/vertical-scaling.yaml
```

## HorizontalScaling

The replicas you set are the replicas **of each data center**: `querynode: 2` runs two in `spoke-1` and two in `spoke-2`. This way the standby can always carry the load of the active one. No running pod restarts.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-hscale
  namespace: demo
spec:
  type: HorizontalScaling
  databaseRef:
    name: milvus-dcdr
  horizontalScaling:
    topology:
      querynode: 2
      streamingnode: 2
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/horizontal-scaling.yaml
```

- A scale down removes one pod of each role at a time from both data centers and waits until they are healthy again. It deletes the volumes of the removed pods.
- One request cannot scale some roles up and others down. Use two requests.
- A Standalone DC-DR Milvus cannot be scaled.

## RotateAuth

KubeDB changes the password of `root` on the active data center and waits until the standby has it, through replication. Then it updates the auth secret. No pod restarts. Connections made with the old password must log in again.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-rotate-auth
  namespace: demo
spec:
  type: RotateAuth
  databaseRef:
    name: milvus-dcdr
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/rotate-auth.yaml
```

To choose the password yourself, name a secret. Milvus accepts 6 to 72 characters.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: milvus-dcdr-new-auth
  namespace: demo
type: kubernetes.io/basic-auth
stringData:
  username: root
  password: "<your new password>"
---
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-rotate-auth-user
  namespace: demo
spec:
  type: RotateAuth
  databaseRef:
    name: milvus-dcdr
  authentication:
    secretRef:
      kind: Secret
      name: milvus-dcdr-new-auth
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/rotate-auth-user-secret.yaml
```

## ReconfigureTLS

Only the certificates can be rotated, with the issuer they already have. The new certificates reach both data centers, then the pods restart in the order of [Restart](#restart).

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-rotate-certs
  namespace: demo
spec:
  type: ReconfigureTLS
  databaseRef:
    name: milvus-dcdr
  tls:
    rotateCertificates: true
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/rotate-certificates.yaml
```

Enabling TLS, removing it, or changing its mode or issuer is refused: the data centers replicate to each other and cannot change at the same moment. Choose TLS when you create the database; see [TLS](/docs/guides/milvus/distributed/tls/index.md).

## UpdateVersion

Only an update to a newer patch version is supported, for example `3.0.0` to `3.0.7`: the data centers replicate between the two versions during the update.

> **Note:** If the database was created on Milvus 2.6.x or 3.0.0 to 3.0.3, its standby may already have lost a transaction, and an update does not repair that. Update a 3.0.x database to 3.0.4 or later, then [rebuild the standby](/docs/guides/milvus/distributed/switchover-failover/index.md#rebuild-a-standby-on-request) once.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-update
  namespace: demo
spec:
  type: UpdateVersion
  databaseRef:
    name: milvus-dcdr
  updateVersion:
    targetVersion: "3.0.7"
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/update-version.yaml
```

The CDC pods get the new version first, because a newer Milvus can refuse the replication stream of an older CDC. The Milvus pods follow, the standby data center first.

> **Warning:** The update never goes back to the old version. If a pod does not start with the new version, the request fails and the database keeps the new version in its spec. Fix the cause, then apply an `UpdateVersion` to the same version to finish it.

If the request keeps waiting on `the replication lag is ..., over the budget`, look at the lag in `status.disasterRecovery`. A lag that shrinks only needs time. One that keeps growing means that the standby no longer follows: [rebuild it](/docs/guides/milvus/distributed/switchover-failover/index.md#rebuild-a-standby-on-request), then apply the `UpdateVersion` again to finish it.

## VolumeExpansion

The volumes grow while the pods run, in the standby data center first. The StorageClass of both data centers must allow volume expansion. Mode `Offline` is refused.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-dcdr-volume
  namespace: demo
spec:
  type: VolumeExpansion
  databaseRef:
    name: milvus-dcdr
  volumeExpansion:
    mode: Online
    streamingnode: 20Gi
  timeout: 30m
  apply: IfReady
```

```bash
kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/day-2-operations/yamls/volume-expansion.yaml
```

If a data center refuses the new size, its request is put back and the ops request fails. Volumes that already grew keep their size. For a Standalone Milvus use `node` instead of `streamingnode`.

## Next Steps

- [TLS on a DC-DR Milvus](/docs/guides/milvus/distributed/tls/index.md).
- [Monitoring a DC-DR Milvus](/docs/guides/milvus/distributed/monitoring/index.md).
