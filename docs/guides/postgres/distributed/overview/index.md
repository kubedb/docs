---
title: Postgres DC-DR Overview
menu:
  docs_{{ .version }}:
    identifier: guides-postgres-distributed-overview
    name: Overview
    parent: guides-postgres-distributed
    weight: 5
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# PostgreSQL across data centers (DC-DR)

KubeDB can run one PostgreSQL database in two data centers. One data center takes the writes; the other streams every change and takes over in a planned switchover or when the active data center is lost. This feature is called **DC-DR** (cross data center disaster recovery).

## How it fits together

<p align="center">
  <img alt="The hub cluster delivers the database pods to data center A and data center B. Data center A is active and takes the writes; data center B streams WAL from it over KubeSlice." src="/docs/guides/postgres/distributed/overview/images/dcdr-overview.svg">
</p>

- **Hub.** One Kubernetes cluster runs KubeDB, the DR control plane and Open Cluster Management. It decides which data center is active, through a Lease, and runs no database pods.
- **Data centers.** Each data center is its own Kubernetes cluster (a *spoke*) with its own Postgres pods and its own Raft group. Raft never stretches across data centers.
- **Network.** KubeSlice connects the clusters. Applications connect to `<db>.<namespace>.svc.slice.local`, which always points to the current primary.

[Concepts](/docs/guides/postgres/distributed/concepts/index.md) explains each part, how split-brain is prevented, and the limitations.

## Choose your path

**Set up**

1. [Build the stretched hub](/docs/guides/postgres/distributed/stretched-hub/index.md): a hub whose etcd survives the loss of one site.
2. [Set up the spoke clusters](/docs/guides/postgres/distributed/spoke-clusters/index.md): register them with OCM and connect them with KubeSlice.
3. [Install KubeDB and dr-controlplane](/docs/guides/postgres/distributed/install/index.md).
4. [Provision a DC-DR Postgres](/docs/guides/postgres/distributed/provision/index.md).

**Operate**

- [Switchover and failover](/docs/guides/postgres/distributed/switchover-failover/index.md): move the writes on purpose, or survive a lost data center.
- [Day-2 operations](/docs/guides/postgres/distributed/day-2-operations/index.md): which PostgresOpsRequests work, and what they do differently across data centers.
- [Horizontal scaling](/docs/guides/postgres/distributed/scaling/index.md) and [Update version](/docs/guides/postgres/distributed/update-version/index.md).

**Protect**

- [Backup, archiving and PITR](/docs/guides/postgres/distributed/backup/index.md), and [Accept a WAL archive gap](/docs/guides/postgres/distributed/wal-archive-gap/index.md).
- [Teardown](/docs/guides/postgres/distributed/teardown/index.md).

## What to expect

Cross data center replication is asynchronous. Measured on a test installation of this guide's topology; see [Data loss and recovery time](/docs/guides/postgres/distributed/concepts/index.md#data-loss-rpo-and-recovery-time-rto) for how and on which release.

| Scenario | Acknowledged writes lost | Writes back after |
|---|---|---|
| Planned switchover | none | about 15 s |
| Primary pod fails inside the active data center | none | 4-6 s |
| Active data center lost | only writes not yet streamed (none in the test) | about 80 s |

> **Note:** After every move of the primary, `<db>.<namespace>.svc.slice.local` needs about 30 s to point to the new primary. Make your applications retry failed connections.

## How to read these pages

- Every command names its cluster with `--kubeconfig`: `$HUB` for the hub, `$S1` and `$S2` for the data centers `spoke-1` and `spoke-2`.
- **Warning** marks a step that can lose data or make two data centers writable. **Note** marks behaviour that differs from a single-cluster Postgres.

## Next Steps

- [Concepts](/docs/guides/postgres/distributed/concepts/index.md).
- [Provision a DC-DR Postgres](/docs/guides/postgres/distributed/provision/index.md), if your clusters are already set up.
