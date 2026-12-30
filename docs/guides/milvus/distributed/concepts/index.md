---
title: Milvus DC-DR Concepts
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-concepts
    name: Concepts
    parent: milvus-distributed
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Milvus DC-DR Concepts

This page explains the parts of a DC-DR Milvus and how they work together. The platform parts (hub, spokes, OCM, KubeSlice, dr-controlplane, the failover Lease) are the same as for a DC-DR Postgres; [Postgres DC-DR Concepts](/docs/guides/postgres/distributed/concepts/index.md) describes them in more detail.

## One complete Milvus per data center

A DC-DR Milvus is one `Milvus` object on the hub with `spec.distributed: true`. KubeDB creates, for each **Member** data center of its PlacementPolicy, a complete Milvus of its own:

| Object (on the spoke) | Purpose |
|---|---|
| PetSet `<db>-<dc>` (Standalone), or one PetSet per role (Distributed) | The Milvus of that data center. The sidecar `milvus-coordinator` (in the mixcoord pod of a Distributed Milvus) opens or closes the data center for client writes, following the failover Lease |
| PetSet `<db>-<dc>-cdc` | Milvus CDC: streams the active data center's write-ahead log to this data center |
| Service and ServiceExport `<db>-<dc>` | This data center's Milvus, on the slice |
| Service and ServiceExport `<db>` | The client Service: points to the active data center |

The objects reach the spokes as OCM ManifestWorks. Nothing runs in the hub's data center (the **Arbiter**), which only breaks ties for the failover Lease.

Each data center has its own Milvus cluster id (`<db>-<dc>`) and its own metadata. The data centers share only what CDC replicates: every insert, delete and DDL of the active data center.

## Storage

**Meta etcd.** Every data center needs its own etcd, set in `spec.disasterRecovery.dataCenters[].metaStorage`. It must be externally managed (`externallyManaged: true`) and reachable from that data center and from the hub. The etcds of two data centers must be different.

**Object storage.** Choose per database:

- **Shared**: set `spec.objectStorage` only. Both data centers use the same object storage and bucket, each under its own root path, `<rootPath>/<dc>`.
- **Dedicated**: set `spec.disasterRecovery.dataCenters[].objectStorage` for every data center, and leave `spec.objectStorage` out. Each data center uses its own object storage secret, which can name a different server, bucket or root path. Two data centers cannot use the same secret.

A shared object storage is simpler and cheaper; a dedicated one keeps each data center's data in that data center, so losing one site's storage does not affect the other. Milvus also keeps its write-ahead log (Woodpecker) in the object storage, so a data center cannot take writes without its object storage.

The storage of a data center cannot be changed after creation, and data centers cannot be added or removed.

## Replication and roles

The active data center's Milvus is the replication **Primary**. The other one is a **Standby** of it: its CDC applies the primary's write-ahead log, and its Milvus refuses client writes with `REPLICATE_VIOLATION`. Reads work on both.

KubeDB writes a heartbeat into a hidden collection of the primary every pass, so the standby's lag can be measured even when no client writes. The lag (`lagSeconds`) is the age of the newest change the standby has applied.

## The failover Lease and the fence

Every DC-DR database follows one primary-DC Lease on the hub, `primary-dc-<group>`, its **failover scope**. Each data center's dr-controlplane agent renews the Lease while it holds it.

The `milvus-coordinator` sidecar of each data center reads the Lease holder from its cluster's marker ConfigMap. It opens its Milvus for client writes only while its own data center holds the Lease, and closes it (Milvus `forceDeny` on writing) when the Lease is elsewhere, or when it cannot tell. So at most one data center accepts client writes, even if the hub is cut off.

The orchestrator on the hub follows the Lease: when the Lease moves, it makes the new holder the replication primary.

## Switchover, failover and rebuild

| Operation | Trigger | What happens |
|---|---|---|
| Planned switchover | Annotation `dr.kubedb.com/switchover-to=<dc>` | The active data center is closed, its last writes reach the target, the roles swap, and the Lease moves. No acknowledged write is lost, and the old primary becomes a standby without a rebuild. |
| Unplanned failover | The active data center, or its Milvus, is lost | The Lease moves to the other data center, and its Milvus is force promoted to primary, if its last observed lag is within `maxFailoverLagSeconds`. Writes not yet replicated are lost. |
| Rebuild | The old primary comes back after a failover | Its data may hold writes the new primary never received, so it cannot simply follow. KubeDB measures those writes from its write-ahead log, and if their span is within `maxRebuildLossSeconds`, wipes that data center (its etcd metadata and its object storage path), starts it empty, seeds it from a backup of the new primary and attaches it as a standby. |

Both budgets can be overridden for one event with an annotation; see [Switchover and failover](/docs/guides/milvus/distributed/switchover-failover/index.md).

## Limitations

- Exactly two Member data centers (`failoverPolicy.mode: TwoDC`).
- Milvus 3.0.4 or later; tested with 3.0.7. Milvus 2.6.x and 3.0.0 to 3.0.3 can lose a replicated transaction in the standby data center without an error, after which the standby refuses all writes once it restarts, so the webhook refuses them for a new DC-DR database.
- Not supported on a DC-DR Milvus yet: `spec.archiver` and `spec.init.archiver`, `spec.halted`, virtual auth Secrets, and `disableSecurity` (CDC needs authentication).
- TLS is chosen at creation, and external mTLS is refused; see [TLS](/docs/guides/milvus/distributed/tls/index.md).
- StorageMigration is refused, and autoscaling is not supported yet; see [Day-2 operations](/docs/guides/milvus/distributed/day-2-operations/index.md).
- The object storage secret is copied to every spoke, because each data center's Milvus reads it.

## Next Steps

- [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md).
