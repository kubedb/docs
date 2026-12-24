---
title: DB2 Failover
menu:
  docs_{{ .version }}:
    identifier: guides-db2-failover-overview
    name: Overview
    parent: guides-db2-failover
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Failover in a DB2 HADR Cluster

When the primary of a DB2 HADR cluster fails, KubeDB promotes the principal standby and brings the old primary back as a standby. This guide shows how that works, how to test it, and what to do in the one case where KubeDB waits for your decision.

## Before You Begin

- You need to have a Kubernetes cluster, and the `kubectl` command-line tool must be configured to communicate with your cluster.

- Install the KubeDB operator in your cluster following the steps [here](/docs/setup/README.md).

- Deploy the `db2-hadr` cluster from the [HADR cluster guide](/docs/guides/db2/clustering/hadr-cluster.md) in the `demo` namespace, create the `ledger` table, and wait until its `HADRPeer` condition is `True`.

## How Failover Works

1. The coordinator container of the primary renews a Kubernetes Lease named `<db2-name>-hadr-primary` every few seconds, but only while Db2 accepts connections.
2. If the primary fails, or is cut off from the network, it can no longer renew the lease. A primary that is cut off from both the Kubernetes API and its standby also stops its own Db2 instance, before the lease expires, so it cannot accept writes.
3. KubeDB waits for the lease to expire. Then it promotes the principal standby, but only if Db2 is still inside the peer window. That guarantees that no committed transaction is lost.
4. The `kubedb.com/role=primary` label moves to the new primary, and the `<db2-name>` service follows it.
5. When the old primary is back, KubeDB makes it a standby. If its logs no longer match the new primary, KubeDB copies the databases to it again.

This applies to the `SYNC` and `NEARSYNC` modes. All databases in `spec.hadr.databases` move to the same pod.

> Failover needs a standby. A standalone `DB2` (`replicas: 1`) is only restarted.

## Test a Failover

Find the primary:

```bash
$ kubectl get pods -n demo -L kubedb.com/role
NAME         READY   STATUS    RESTARTS   AGE     ROLE
db2-hadr-0   2/2     Running   0          7m41s   primary
db2-hadr-1   2/2     Running   0          6m12s   standby
```

Insert a row on it:

```bash
$ kubectl exec -it -n demo db2-hadr-0 -c db2 -- su - db2inst1
$ db2 connect to TESTDB
$ db2 "insert into ledger values (100,'before-failover')"
DB20000I  The SQL command completed successfully.
$ exit
```

Now delete the primary pod:

```bash
$ kubectl delete pod -n demo db2-hadr-0
pod "db2-hadr-0" deleted from demo namespace
```

After about 30 seconds, `db2-hadr-1` is the primary. The old primary has no role until it has rejoined:

```bash
$ kubectl get pods -n demo -L kubedb.com/role
NAME         READY   STATUS    RESTARTS   AGE     ROLE
db2-hadr-0   2/2     Running   0          6s
db2-hadr-1   2/2     Running   0          6m45s   primary
```

The row is on the new primary, which also accepts writes:

```bash
$ kubectl exec -it -n demo db2-hadr-1 -c db2 -- su - db2inst1
$ db2 connect to TESTDB
$ db2 -x "select count(*), max(id) from ledger"
          4         100
$ db2 "insert into ledger values (101,'after-failover')"
DB20000I  The SQL command completed successfully.
$ exit
```

Wait for the old primary to rejoin:

```bash
$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer --timeout=10m
db2.kubedb.com/db2-hadr condition met

$ kubectl get pods -n demo -L kubedb.com/role
NAME         READY   STATUS    RESTARTS   AGE     ROLE
db2-hadr-0   2/2     Running   0          56s     standby
db2-hadr-1   2/2     Running   0          7m35s   primary
```

The operator log shows each step:

```bash
$ kubectl logs -n kubedb kubedb-kubedb-provisioner-0 -c operator | grep db2-hadr | grep -E "lease|promoting|as a standby|rejoined"
"db2-hadr-1 can be promoted losslessly, but the primary lease is still held by db2-hadr-0; waiting for it to expire so a primary that is only cut off has stopped itself first" db2="demo/db2-hadr"
"primary lease moved" db2="demo/db2-hadr" from="db2-hadr-0" to="db2-hadr-1"
"promoting standby (lossless)" db2="demo/db2-hadr" pod="db2-hadr-1" databases="TESTDB,SALES"
"started the old primary as a standby; waiting for it to catch up" db2="demo/db2-hadr" database="TESTDB" pod="db2-hadr-0"
"started the old primary as a standby; waiting for it to catch up" db2="demo/db2-hadr" database="SALES" pod="db2-hadr-0"
"rejoined without a re-seed" db2="demo/db2-hadr" database="TESTDB" pod="db2-hadr-0" hadrState="PEER"
"rejoined without a re-seed" db2="demo/db2-hadr" database="SALES" pod="db2-hadr-0" hadrState="PEER"
```

## How Long Does a Failover Take

The time depends on how the primary fails. These were measured on a small, single node test cluster with the default timeouts:

| Failure                                        | New primary after |
|------------------------------------------------|:-----------------:|
| Primary pod deleted                            | 33 s              |
| Db2 crashed on the primary                     | 31 s              |
| Primary pod cut off from the network           | 68-76 s            |

A network failure takes longer because Db2 waits `spec.hadr.timeoutSeconds` before it treats the connection as lost.

## Forced Failover

If no standby can take over without losing data, KubeDB does not promote anything. This happens when the peer window has closed, for example because the KubeDB operator was down while the primary failed. The `HADRPeer` condition then has the reason `NoPrimary`:

```bash
$ kubectl get db2 -n demo db2-hadr -o jsonpath='{.status.conditions[?(@.type=="HADRPeer")].reason}: {.status.conditions[?(@.type=="HADRPeer")].message}{"\n"}'
NoPrimary: no primary, and no standby is eligible for a lossless takeover; blocked by pod 0: TESTDB(REMOTE_CATCHUP_PENDING), SALES(REMOTE_CATCHUP_PENDING)

$ kubectl get pods -n demo -L kubedb.com/role
NAME         READY   STATUS    RESTARTS   AGE   ROLE
db2-hadr-0   2/2     Running   0          20m   standby
db2-hadr-1   2/2     Running   0          12m   standby
```

While there is no primary, the `DB2` object is `NotReady`:

```bash
$ kubectl get db2 -n demo db2-hadr
NAME       TYPE                  VERSION    STATUS     AGE
db2-hadr   kubedb.com/v1alpha2   11.5.8.0   NotReady   18m
```

If you can bring the old primary back, do that first. KubeDB then continues without any data loss.

If the old primary is lost, you can force a standby to take over by naming it in an annotation.

> **Warning:** Transactions that were committed on the old primary after the standby lost contact with it may be lost.

```bash
$ kubectl annotate db2 -n demo db2-hadr kubedb.com/db2-hadr-force-failover-to=db2-hadr-0
db2.kubedb.com/db2-hadr annotated
```

KubeDB promotes the pod, removes the annotation, and records the decision in the `HADRDataLossAccepted` condition:

```bash
$ kubectl get db2 -n demo db2-hadr -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}' | grep DataLoss
HADRDataLossAccepted=True ForcedFailover: db2-hadr-0 promoted BY FORCE outside the peer window at 2026-12-24T10:58:59Z for TESTDB, SALES; transactions committed on the old primary after its standby disconnected may be lost
```

If the old primary comes back later, it becomes a standby of the new primary.

## Cleaning Up

To clean up the Kubernetes resources created by this tutorial, run:

```bash
$ kubectl delete db2 -n demo db2-hadr
db2.kubedb.com "db2-hadr" deleted
$ kubectl delete ns demo
namespace "demo" deleted
```

## Next Steps

- Learn how to [run a DB2 HADR cluster](/docs/guides/db2/clustering/hadr-cluster.md).
- Want to hack on KubeDB? Check our [contribution guidelines](/docs/CONTRIBUTING.md).
