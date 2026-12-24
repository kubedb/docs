---
title: Milvus DC-DR Overview
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-overview
    name: Overview
    parent: milvus-distributed
    weight: 5
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Milvus across data centers (DC-DR)

KubeDB can run one Milvus in two data centers. One data center takes the writes; the other receives every change through Milvus CDC and takes over in a planned switchover or when the active data center is lost. This feature is called **DC-DR** (cross data center disaster recovery).

## How it fits together

- **Hub.** One Kubernetes cluster runs KubeDB, the DR control plane and Open Cluster Management. It decides which data center is active, through a Lease, and runs no Milvus pods.
- **Data centers.** Each data center is its own Kubernetes cluster (a *spoke*) with a complete Milvus of its own: Standalone, or Distributed (mixcoord, datanode, querynode, streamingnode, proxy). Each data center has its own meta etcd. The object storage can be one per data center or shared by both.
- **Replication.** A CDC pod in each data center streams the active data center's write-ahead log to the other one. The standby Milvus refuses client writes.
- **Network.** KubeSlice connects the clusters. Applications connect to `<db>.<namespace>.svc.slice.local`, which always points to the active data center.

[Concepts](/docs/guides/milvus/distributed/concepts/index.md) explains each part, how split-brain is prevented, and the limitations.

## Choose your path

**Set up**

1. Build the hub, set up the spoke clusters and install KubeDB and dr-controlplane. These steps are the same for every database: follow [Build the stretched hub](/docs/guides/postgres/distributed/stretched-hub/index.md), [Set up the spoke clusters](/docs/guides/postgres/distributed/spoke-clusters/index.md) and [Install KubeDB and dr-controlplane](/docs/guides/postgres/distributed/install/index.md), with the `Milvus` feature gate enabled.
2. [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md): Standalone or Distributed, with shared or per data center object storage.

**Operate**

- [Switchover and failover](/docs/guides/milvus/distributed/switchover-failover/index.md): move the writes on purpose, or survive a lost data center.
- [Day-2 operations](/docs/guides/milvus/distributed/day-2-operations/index.md): restart, reconfigure, scale, rotate the password, update the version, expand the volumes.
- [TLS](/docs/guides/milvus/distributed/tls/index.md) and [monitoring](/docs/guides/milvus/distributed/monitoring/index.md).
- [Teardown](/docs/guides/milvus/distributed/teardown/index.md).

## What to expect

Cross data center replication is asynchronous. Measured on a test installation of this guide's topology (Standalone and Distributed, shared and dedicated object storage; Milvus 2.6.27 and 3.0.0), with a client that writes one row per second through the slice name:

| Scenario | Acknowledged writes lost | Writes back after |
|---|---|---|
| Planned switchover | none | 30-55 s (`Steady` after 25-45 s) |
| Active data center lost | only writes not yet replicated (at most 1 per failover in the tests); KubeDB counts them and holds the rebuild until you accept the loss | about 2 min |
| Active data center's Milvus lost, data center alive | as above, after you hand the Lease over | 65-95 s after the handoff |
| The old active data center comes back | none; it is rebuilt as a standby by itself, or waits for you if it holds writes the new primary never received | - |

> **Note:** After every move of the active data center, `<db>.<namespace>.svc.slice.local` needs about 30 s to point to the new one. Until then, writes reach the old data center and fail with `REPLICATE_VIOLATION`, or the connection fails. Make your applications retry failed requests on a new connection.

## How to read these pages

- Every command names its cluster with `--kubeconfig`: `$HUB` for the hub, `$S1` and `$S2` for the data centers `spoke-1` and `spoke-2`.
- **Warning** marks a step that can lose data. **Note** marks behaviour that differs from a single-cluster Milvus.

## Next Steps

- [Concepts](/docs/guides/milvus/distributed/concepts/index.md).
- [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md), if your clusters are already set up.
