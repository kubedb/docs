---
title: Provision a DC-DR Milvus
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-provision
    name: Provision
    parent: milvus-distributed
    weight: 50
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Provision a DC-DR Milvus

This page creates a Milvus that runs in `spoke-1` (DC A) and `spoke-2` (DC B), with the hub as the Arbiter data center. It then writes data, and checks that the data reaches the other data center and that applications can connect from any cluster.

You choose two things:

| Choice | Options | Sample |
|---|---|---|
| Topology of each data center | `Standalone`: one Milvus pod per data center. `Distributed`: mixcoord, datanode, querynode, streamingnode and proxy per data center | |
| Object storage | **Shared**: one object storage for both data centers, each under its own root path. **Dedicated**: an object storage secret per data center | |
| Standalone, shared | | [milvus-standalone-shared.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-standalone-shared.yaml) |
| Standalone, dedicated | | [milvus-standalone-dedicated.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-standalone-dedicated.yaml) |
| Distributed, shared | | [milvus-distributed-shared.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-distributed-shared.yaml) |
| Distributed, dedicated | | [milvus-distributed-dedicated.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-distributed-dedicated.yaml) |

The rest of the page is the same for all four.

> **Note:** YAML files used in this tutorial are stored in [docs/guides/milvus/distributed/provision/yamls](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls) directory of [kubedb/docs](https://github.com/kubedb/docs) repository.

## Before You Begin

- Set up the hub and the spokes, and install KubeDB with the `Milvus` feature gate and dr-controlplane, as in [Install KubeDB and dr-controlplane](/docs/guides/postgres/distributed/install/index.md). All three `dc-health-*` Leases must be fresh.
- You should be familiar with the [Milvus](/docs/guides/milvus/concepts/milvus.md) CRD and with [Concepts](/docs/guides/milvus/distributed/concepts/index.md).
- The namespace `demo` must exist in all three clusters and be an application namespace of the slice.
- You need an S3 compatible object storage (MinIO, AWS S3, ...) reachable from both spokes.

```bash
export HUB=~/dcdr/hub.kubeconfig S1=~/dcdr/spoke-1.kubeconfig S2=~/dcdr/spoke-2.kubeconfig
```

Pick a `MilvusVersion` from the KubeDB catalog. DC-DR needs Milvus `2.6.16` or later, including `3.0.0`; this guide uses `2.6.27`:

```bash
$ kubectl --kubeconfig $HUB get milvusversion 2.6.27
```

> **Note:** The steps are the same for Milvus `3.0.0`; set `version: "3.0.0"` in the Milvus object. KubeDB sets `dataCoord.import.enableL0Import: true` in every data center, because the rebuild seeds the old primary by bulk importing a backup that includes delete (L0) segments, and Milvus 3.0 turns L0 import off by default. A value for it in `spec.configuration` is ignored.

## Step 1: Create the failover group and the PlacementPolicy

### FailoverGroup

Every database follows one primary-DC Lease, its *failover scope*, and all databases in a scope fail over together. Give each DC-DR Milvus a failover group of its own:

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: FailoverGroup
metadata:
  name: milvus-dcdr
spec: {}
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/failovergroup.yaml
failovergroup.apps.k8s.appscode.com/milvus-dcdr created
```

> **Warning:** Databases whose PlacementPolicy has no `failoverPolicy.failoverGroupRef` share the default scope, the Lease `primary-dc`. A switchover or failover of any one of them moves **all** of them, including databases of other kinds.

### PlacementPolicy

The PlacementPolicy, on the hub, names the data centers and which of them take part in failover:

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: PlacementPolicy
metadata:
  name: milvus-dcdr
spec:
  clusterSpreadConstraint:
    distributionRules:
    - clusterName: spoke-1
      replicaIndices: [0]
      role: Member
    - clusterName: spoke-2
      replicaIndices: [1]
      role: Member
    - clusterName: hub
      replicaIndices: []
      role: Arbiter
    failoverPolicy:
      mode: TwoDC
      failoverGroupRef:
        name: milvus-dcdr
    slice:
      projectNamespace: kubeslice-demo-distributed-postgres
      sliceName: demo-slice
```

- `distributionRules[].clusterName` is the OCM ManagedCluster name, which is the data center name.
- `role: Member` marks a data center that runs a Milvus and can become active. `role: Arbiter` marks a data center that runs no Milvus and only breaks ties.
- For Milvus, `replicaIndices` only has to give each Member one distinct index: every Member runs a complete Milvus, whose size comes from the Milvus object.
- `failoverPolicy.failoverGroupRef.name` selects the Lease `primary-dc-milvus-dcdr`.
- `slice` names the KubeSlice project namespace and slice.

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/placementpolicy.yaml
placementpolicy.apps.k8s.appscode.com/milvus-dcdr created

$ kubectl --kubeconfig $HUB -n dc-failover get lease primary-dc-milvus-dcdr
NAME                     HOLDER    AGE
primary-dc-milvus-dcdr   spoke-2   20s
```

> **Important:** Use one PlacementPolicy and one FailoverGroup per DC-DR database. KubeDB derives the per data center policies `<policy>-<dc>` from it and deletes them with the database.

## Step 2: Create a meta etcd in each data center

Each data center needs its own etcd for the Milvus metadata, reachable from that data center and from the hub. [meta-etcd-spoke-1.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/meta-etcd-spoke-1.yaml) runs a single-member etcd on a spoke and exports it on the slice as `milvus-dcdr-etcd-spoke-1.demo.svc.slice.local:2379`; [meta-etcd-spoke-2.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/meta-etcd-spoke-2.yaml) does the same for `spoke-2`. Any etcd works, for example a KubeDB `Etcd` or one you already run; for production, run three members.

```bash
$ kubectl --kubeconfig $S1 apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/meta-etcd-spoke-1.yaml
service/milvus-dcdr-etcd-spoke-1 created
statefulset.apps/milvus-dcdr-etcd-spoke-1 created
serviceexport.networking.kubeslice.io/milvus-dcdr-etcd-spoke-1 created

$ kubectl --kubeconfig $S2 apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/meta-etcd-spoke-2.yaml
service/milvus-dcdr-etcd-spoke-2 created
statefulset.apps/milvus-dcdr-etcd-spoke-2 created
serviceexport.networking.kubeslice.io/milvus-dcdr-etcd-spoke-2 created
```

Check from the hub that both answer on the slice (about 30 s after creation):

```bash
$ kubectl --kubeconfig $HUB -n demo run etcd-check --rm -i --restart=Never --image=busybox:1.36 -- \
    sh -c 'sleep 20; for d in spoke-1 spoke-2; do wget -qO- -T 5 http://milvus-dcdr-etcd-$d.demo.svc.slice.local:2379/health; echo; done'
{"health":"true","reason":""}
{"health":"true","reason":""}
```

The KubeSlice sidecar keeps the pod running after the command; delete it with `kubectl --kubeconfig $HUB -n demo delete pod etcd-check`.

> **Warning:** An etcd and an object storage path must be empty when a Milvus is created on them. Never point a new Milvus at the etcd or the object storage path of an earlier one; see [Teardown](/docs/guides/milvus/distributed/teardown/index.md).

## Step 3: Create the object storage secret(s)

The secret holds the address and credentials of an S3 compatible object storage, on the hub. KubeDB copies it to the spokes. Keys: `address`, `port`, `bucketName`, `rootPath`, `accessKeyID`, `secretAccessKey`, and optionally `useSSL`. The buckets must exist.

**Shared object storage**, one secret. The data centers use `<rootPath>/spoke-1` and `<rootPath>/spoke-2` in the bucket:

```bash
$ kubectl --kubeconfig $HUB -n demo create secret generic milvus-dcdr-objstore \
    --from-literal=address=<s3-host> --from-literal=port=<s3-port> \
    --from-literal=bucketName=milvus-dcdr --from-literal=rootPath=shared \
    --from-literal=accessKeyID=<access-key> --from-literal=secretAccessKey=<secret-key>
secret/milvus-dcdr-objstore created
```

**Dedicated object storage**, one secret per data center. They may name different servers or buckets; here each data center has its own bucket:

```bash
$ for dc in spoke-1 spoke-2; do
    kubectl --kubeconfig $HUB -n demo create secret generic milvus-dcdr-objstore-$dc \
      --from-literal=address=<s3-host-of-$dc> --from-literal=port=<s3-port> \
      --from-literal=bucketName=milvus-dcdr-$dc --from-literal=rootPath=milvus \
      --from-literal=accessKeyID=<access-key> --from-literal=secretAccessKey=<secret-key>
  done
secret/milvus-dcdr-objstore-spoke-1 created
secret/milvus-dcdr-objstore-spoke-2 created
```

For an object storage that serves a certificate from a private CA, see [spec.objectStorage.tls](/docs/guides/milvus/concepts/milvus.md); the same `tls` field is allowed in `dataCenters[].objectStorage`.

## Step 4: Create the Milvus

Standalone with shared object storage, [milvus-standalone-shared.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-standalone-shared.yaml):

```yaml
apiVersion: kubedb.com/v1alpha2
kind: Milvus
metadata:
  name: milvus-dcdr
  namespace: demo
spec:
  version: "2.6.27"
  distributed: true
  topology:
    mode: Standalone
  storageType: Durable
  storage:
    accessModes: [ReadWriteOnce]
    resources:
      requests:
        storage: 10Gi
  objectStorage:
    configSecret:
      name: milvus-dcdr-objstore
  disasterRecovery:
    maxFailoverLagSeconds: 30
    maxRebuildLossSeconds: 0
    dataCenters:
    - name: spoke-1
      metaStorage:
        externallyManaged: true
        endpoints:
        - http://milvus-dcdr-etcd-spoke-1.demo.svc.slice.local:2379
    - name: spoke-2
      metaStorage:
        externallyManaged: true
        endpoints:
        - http://milvus-dcdr-etcd-spoke-2.demo.svc.slice.local:2379
  podTemplate:
    spec:
      podPlacementPolicy:
        name: milvus-dcdr
  deletionPolicy: WipeOut
```

- `spec.distributed: true` with a PlacementPolicy that has a `failoverPolicy` makes this a DC-DR Milvus.
- `spec.topology` is the topology of **each** data center.
- `spec.objectStorage` is the shared object storage. For dedicated object storage, leave it out and set `objectStorage` in every `dataCenters[]` entry instead (see below).
- `spec.disasterRecovery.dataCenters` lists every Member data center of the PlacementPolicy, with its meta etcd.
- `maxFailoverLagSeconds` (default `30`): an unplanned failover promotes the standby without asking only if its last observed lag was within this budget.
- `maxRebuildLossSeconds` (default `0`): when the old primary comes back after a failover, KubeDB rebuilds it without asking only if the writes it would discard span at most this many seconds. `0` means it rebuilds alone only when nothing is discarded.
- `spec.podTemplate.spec.podPlacementPolicy` names the PlacementPolicy from Step 1.

The other three samples differ only in these parts.

Dedicated object storage ([milvus-standalone-dedicated.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-standalone-dedicated.yaml)): no `spec.objectStorage`; each data center names its own secret:

```yaml
  disasterRecovery:
    maxFailoverLagSeconds: 30
    maxRebuildLossSeconds: 0
    dataCenters:
    - name: spoke-1
      metaStorage:
        externallyManaged: true
        endpoints:
        - http://milvus-dcdr-etcd-spoke-1.demo.svc.slice.local:2379
      objectStorage:
        configSecret:
          name: milvus-dcdr-objstore-spoke-1
    - name: spoke-2
      metaStorage:
        externallyManaged: true
        endpoints:
        - http://milvus-dcdr-etcd-spoke-2.demo.svc.slice.local:2379
      objectStorage:
        configSecret:
          name: milvus-dcdr-objstore-spoke-2
```

Distributed topology ([milvus-distributed-shared.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-distributed-shared.yaml), [milvus-distributed-dedicated.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-distributed-dedicated.yaml)): `spec.topology` instead of the Standalone `topology` and `storage`. Keep `spec.storageType: Durable`; the streaming node's PVC comes from `streamingnode.storage`:

```yaml
  storageType: Durable
  topology:
    mode: Distributed
    distributed:
      mixcoord:
        replicas: 1
      datanode:
        replicas: 1
      querynode:
        replicas: 1
      proxy:
        replicas: 1
      streamingnode:
        replicas: 1
        storageType: Durable
        storage:
          accessModes: [ReadWriteOnce]
          resources:
            requests:
              storage: 10Gi
```

Create the one you chose:

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-standalone-shared.yaml
milvus.kubedb.com/milvus-dcdr created
```

The webhook refuses, among others: a data center without its own etcd, two data centers on the same etcd, a data center with neither its own nor a shared object storage, a `spec.objectStorage` that no data center uses, two data centers on the same object storage secret, and a Milvus older than `2.6.16`.

## Step 5: Wait for Ready, Steady and protected

```bash
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -w
NAME          VERSION   STATUS   AGE
milvus-dcdr   2.6.27    Ready    2m6s
```

`Ready` alone is not enough for a DC-DR database. Check the DC-DR status as well:

```bash
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{.status.phase} {.status.disasterRecovery.phase} active={.status.disasterRecovery.activeDC} protected={.status.disasterRecovery.protected}{"\n"}{range .status.disasterRecovery.dataCenters[*]}  {.clusterName} {.replicationRole} reachable={.reachable} lag={.lagSeconds}{"\n"}{end}'
Ready Steady active=spoke-2 protected=true
  spoke-1 Standby reachable=true lag=0
  spoke-2 Primary reachable=true lag=
```

The database is ready for use when:

- the phase is `Ready` and the DR phase is `Steady`;
- `protected` is `true`;
- the active data center is the `Primary`, and the other one is a `Standby` with a small `lag` (seconds).

The first active data center is the holder of the group's Lease; here it is `spoke-2`. In the test runs of this guide, a Standalone Milvus was `Steady` and protected about 1 minute after creation and `Ready` after about 2 minutes; a Distributed one takes a few minutes more. The full status:

```bash
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{.status.disasterRecovery}' | python3 -m json.tool
{
    "activeDC": "spoke-2",
    "dataCenters": [
        {
            "clusterID": "milvus-dcdr-spoke-1",
            "clusterName": "spoke-1",
            "healthy": true,
            "lagObservedAt": "2026-12-06T08:43:54Z",
            "lagSeconds": 0,
            "lastSeenAt": "2026-12-06T08:43:54Z",
            "reachable": true,
            "replicationRole": "Standby"
        },
        {
            "clusterID": "milvus-dcdr-spoke-2",
            "clusterName": "spoke-2",
            "healthy": true,
            "lastSeenAt": "2026-12-06T08:43:54Z",
            "reachable": true,
            "replicationRole": "Primary"
        }
    ],
    "lastProtectedAt": "2026-12-06T08:43:56Z",
    "lastTransitionTime": "2026-12-06T08:42:10Z",
    "phase": "Steady",
    "protected": true,
    "protectionMessage": "spoke-1 follows spoke-2 0s behind"
}
```

## Step 6: Inspect what was created

On the hub, KubeDB created one PlacementPolicy per data center (`<policy>-<dc>`) and the PetSets that the PetSet controller delivers to the spokes:

```bash
$ kubectl --kubeconfig $HUB -n demo get petset
NAME                             AGE
milvus-dcdr-spoke-1              2m11s
milvus-dcdr-spoke-1-cdc          2m9s
milvus-dcdr-spoke-1-dcdr-agent   2m12s
milvus-dcdr-spoke-2              2m7s
milvus-dcdr-spoke-2-cdc          2m6s
milvus-dcdr-spoke-2-dcdr-agent   2m9s

$ kubectl --kubeconfig $HUB get placementpolicy
NAME                  AGE
milvus-dcdr           11m
milvus-dcdr-spoke-1   2m12s
milvus-dcdr-spoke-2   2m9s
```

A Distributed Milvus has one PetSet per role and data center instead of `milvus-dcdr-<dc>`, for example `milvus-dcdr-spoke-1-mixcoord` and `milvus-dcdr-spoke-1-proxy`.

The pods run on the spokes. Only the active data center's Milvus carries `dr.kubedb.com/active=true`, which selects it for the client Service:

```bash
$ kubectl --kubeconfig $S2 -n demo get pods -l app.kubernetes.io/instance=milvus-dcdr -L dr.kubedb.com/active
NAME                               READY   STATUS    RESTARTS   AGE     ACTIVE
milvus-dcdr-spoke-2-0              2/2     Running   0          2m11s   true
milvus-dcdr-spoke-2-cdc-0          2/2     Running   0          2m9s
milvus-dcdr-spoke-2-dcdr-agent-0   2/2     Running   0          2m13s

$ kubectl --kubeconfig $S1 -n demo get pods -l app.kubernetes.io/instance=milvus-dcdr -L dr.kubedb.com/active
NAME                               READY   STATUS    RESTARTS   AGE     ACTIVE
milvus-dcdr-spoke-1-0              2/2     Running   0          2m11s
milvus-dcdr-spoke-1-cdc-0          2/2     Running   0          2m9s
milvus-dcdr-spoke-1-dcdr-agent-0   2/2     Running   0          2m12s
```

In a Distributed Milvus the proxy pods carry the label, since clients connect to the proxy:

```bash
$ kubectl --kubeconfig $S2 -n demo get pods -l app.kubernetes.io/instance=milvus-dcdr -L dr.kubedb.com/active
NAME                                  READY   STATUS    RESTARTS   AGE     ACTIVE
milvus-dcdr-spoke-2-cdc-0             2/2     Running   0          2m40s
milvus-dcdr-spoke-2-datanode-0        2/2     Running   0          2m46s
milvus-dcdr-spoke-2-dcdr-agent-0      2/2     Running   0          2m49s
milvus-dcdr-spoke-2-mixcoord-0        2/2     Running   0          2m48s
milvus-dcdr-spoke-2-proxy-0           2/2     Running   0          2m44s   true
milvus-dcdr-spoke-2-querynode-0       2/2     Running   0          2m42s
milvus-dcdr-spoke-2-streamingnode-0   2/2     Running   0          2m41s
```

The second container of each pod is the KubeSlice sidecar. The objects reach each spoke as OCM ManifestWorks, in that cluster's namespace on the hub:

```bash
$ kubectl --kubeconfig $HUB -n spoke-1 get manifestwork | grep milvus-dcdr
data-milvus-dcdr-spoke-1-0         2m11s
demo-milvus-dcdr-rbac              2m12s
demo-milvus-dcdr-services          2m12s
demo-milvus-dcdr-spoke-1-secrets   2m12s
milvus-dcdr-spoke-1-0              2m11s
milvus-dcdr-spoke-1-cdc-0          2m9s
milvus-dcdr-spoke-1-dcdr-agent-0   2m12s
```

The client Service `milvus-dcdr` and the per data center Services are exported on the slice, on the gRPC port 19530 and the REST port 8080:

```bash
$ kubectl --kubeconfig $S2 -n demo get serviceexport | grep milvus-dcdr
milvus-dcdr                demo-slice   19530/TCP,8080/TCP   1   READY   ["milvus-dcdr.demo.svc.cluster.local","milvus-dcdr.demo.svc.slice.local"]
milvus-dcdr-spoke-1        demo-slice   19530/TCP,8080/TCP       READY   ["milvus-dcdr-spoke-1.demo.svc.cluster.local","milvus-dcdr-spoke-1.demo.svc.slice.local"]
milvus-dcdr-spoke-2        demo-slice   19530/TCP,8080/TCP   1   READY   ["milvus-dcdr-spoke-2.demo.svc.cluster.local","milvus-dcdr-spoke-2.demo.svc.slice.local"]
```

## Step 7: Connect a client, write data and see it in the other data center

Applications connect to `milvus-dcdr.demo.svc.slice.local` (gRPC `19530`, REST `8080`) from any cluster on the slice. This name always points to the active data center. The credentials are in the Secret `demo/milvus-dcdr-auth`, which KubeDB also delivers to every spoke.

The application must run in an application namespace of the slice, so that KubeSlice injects its sidecar. [milvus-client.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-client.yaml) runs a small REST client, `milvus-cli`, in `demo` on spoke-1. It uses the collection `ledger` and logs every acknowledged id, so that you can check later that none was lost:

| Command | Does |
|---|---|
| `milvus-cli create` | creates the collection `ledger` |
| `milvus-cli write <from> <count>` | inserts ids `<from>` .. `<from>+<count>-1` |
| `milvus-cli probe <from> <count>` | inserts one id per second, on a new connection each, and logs `ack` or `fail` to `/tmp/probe.log` |
| `milvus-cli count` | number of rows |
| `milvus-cli missing` | acknowledged ids that are not in the collection |
| `milvus-cli role` | `writable`, or the error a write gets |

`MILVUS_HOST` selects the server; the default is the client Service. Set it to `milvus-dcdr-<dc>.demo.svc.slice.local` to talk to one data center.

```bash
$ kubectl --kubeconfig $S1 apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-client.yaml
configmap/milvus-dcdr-client created
pod/milvus-dcdr-client created

$ alias mc1="kubectl --kubeconfig $S1 -n demo exec milvus-dcdr-client -c client --"
```

> **Note:** KubeSlice connects a new pod to the slice a few seconds after it starts. If `milvus-cli create` prints nothing, run it again.

Create the collection and write 200 rows through the client Service:

```bash
$ mc1 milvus-cli create
{"code":0,"data":{}}

$ mc1 milvus-cli write 1 200
acknowledged 200 of 200

$ mc1 milvus-cli count
200
```

Read the same collection from the standby data center, `spoke-1`. It has every row, and refuses writes:

```bash
$ mc1 env MILVUS_HOST=milvus-dcdr-spoke-1.demo.svc.slice.local milvus-cli missing
acknowledged 200, present 200, missing:
none

$ mc1 env MILVUS_HOST=milvus-dcdr-spoke-1.demo.svc.slice.local milvus-cli role
{"code":65535,"message":"code: STREAMING_CODE_REPLICATE_VIOLATION, cause: non-replicate message cannot be received in secondary role"}
```

The client in DC A wrote to the active Milvus in DC B over the slice. After every move of the active data center, the slice name needs about 30 s to point to the new one. Make your application retry failed requests on a new connection.

## Cleaning up

Keep `milvus-dcdr` and `milvus-dcdr-client` for the next page, [Switchover and failover](/docs/guides/milvus/distributed/switchover-failover/index.md). To delete the database now, see [Teardown](/docs/guides/milvus/distributed/teardown/index.md).

## Next Steps

- [Switchover and failover](/docs/guides/milvus/distributed/switchover-failover/index.md).
