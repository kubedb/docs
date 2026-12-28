---
title: Switchover and Failover of a DC-DR Milvus
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-switchover-failover
    name: Switchover and Failover
    parent: milvus-distributed
    weight: 60
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Switchover and Failover of a DC-DR Milvus

This page moves the active data center of a DC-DR Milvus:

| Operation | When to use it | Data loss | How |
|---|---|---|---|
| [Planned switchover](#planned-switchover) | Both data centers are healthy; you want the writes elsewhere (maintenance, failback) | None | Annotate the Milvus |
| [Unplanned failover](#unplanned-failover) | The active data center, or its Milvus, is lost | Writes not yet replicated | Automatic |
| [Rebuild of the old primary](#rebuild-of-the-old-primary) | The lost data center comes back | Writes only it holds, within a budget | Automatic |
| [Failback](#failback) | After a failover, the old data center is a standby again | None | Planned switchover |

> **Note:** YAML files used in this tutorial are stored in [docs/guides/milvus/distributed/provision/yamls](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls) directory of [kubedb/docs](https://github.com/kubedb/docs) repository.

## Before You Begin

- Provision `milvus-dcdr` and the client pod as in [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md). Everything on this page works the same for every topology and object storage choice.
- Read [Concepts](/docs/guides/milvus/distributed/concepts/index.md), in particular the failover scope.

```bash
export HUB=~/dcdr/hub.kubeconfig S1=~/dcdr/spoke-1.kubeconfig S2=~/dcdr/spoke-2.kubeconfig
alias mc1="kubectl --kubeconfig $S1 -n demo exec milvus-dcdr-client -c client --"
```

### Check before you start

Every operation moves the whole failover scope: all databases that follow the Lease `primary-dc-milvus-dcdr`. Start a planned operation only when the database is `Ready`, `Steady` and `protected`, and the standby is caught up:

```bash
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{.status.phase} {.status.disasterRecovery.phase} active={.status.disasterRecovery.activeDC} protected={.status.disasterRecovery.protected}{"\n"}{range .status.disasterRecovery.dataCenters[*]}  {.clusterName} {.replicationRole} lag={.lagSeconds}{"\n"}{end}'
Ready Steady active=spoke-2 protected=true
  spoke-1 Standby lag=0
  spoke-2 Primary lag=
```

To watch an operation, print this line every few seconds, together with the Lease holder:

```bash
$ while true; do
    echo "$(date -u +%T) $(kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{.status.phase} {.status.disasterRecovery.phase} active={.status.disasterRecovery.activeDC} protected={.status.disasterRecovery.protected} rebuild={.status.disasterRecovery.rebuild.step}') lease=$(kubectl --kubeconfig $HUB -n dc-failover get lease primary-dc-milvus-dcdr -o jsonpath='{.spec.holderIdentity}')"
    sleep 5
  done
```

The example outputs on this page were recorded with the client writing one row per second through `milvus-dcdr.demo.svc.slice.local` (`mc1 milvus-cli probe <from> <count>`), and every acknowledged id was checked afterwards on both data centers (`milvus-cli missing`). Your timings will differ with your network and load.

## Planned switchover

A planned switchover closes the active data center for writes, waits until the target has applied everything, swaps the replication roles and moves the Lease. No acknowledged write is lost, and the old active data center stays a standby of the new one, without a rebuild.

Start the probe, then set the target data center on the Milvus object:

```bash
$ mc1 sh -c 'nohup milvus-cli probe 10000 360 >/dev/null 2>&1 &'

$ kubectl --kubeconfig $HUB -n demo annotate milvus milvus-dcdr dr.kubedb.com/switchover-to=spoke-1 --overwrite
milvus.kubedb.com/milvus-dcdr annotated
```

Observed sequence (Milvus phase, DR phase, active data center, `protected`, holder of `primary-dc-milvus-dcdr`):

| Time | Status | Lease |
|---|---|---|
| 08:44:17 | annotation set | spoke-2 |
| 08:44:26 | `Ready FailingOver active=spoke-2 protected=true` | spoke-2 |
| 08:44:36 | `Critical Degraded` (roles swapped: spoke-1 Primary, spoke-2 Standby) | - |
| 08:44:41 | `Critical Degraded` | spoke-1 |
| 08:44:52 | `Ready Steady active=spoke-1 protected=true` | spoke-1 |

The new data center was `Steady` 35 s after the request. When the switchover completes, KubeDB removes the `switchover-to` and `switchover-started` annotations. Only the new active data center's Milvus carries `dr.kubedb.com/active=true` now:

```bash
$ kubectl --kubeconfig $S1 -n demo get pods -l app.kubernetes.io/instance=milvus-dcdr -L dr.kubedb.com/active
NAME                               READY   STATUS    RESTARTS   AGE   ACTIVE
milvus-dcdr-spoke-1-0              2/2     Running   0          4m    true
milvus-dcdr-spoke-1-cdc-0          2/2     Running   0          4m
milvus-dcdr-spoke-1-dcdr-agent-0   2/2     Running   0          4m
```

What the client saw: writes failed from 08:44:24 to 08:45:18 and succeeded again from then on. Most failures were `REPLICATE_VIOLATION` from the old data center, which the slice name still pointed to; the last few were connection errors while the slice endpoints changed. **No acknowledged write was lost**: every acknowledged id is present in both data centers:

```bash
$ for dc in spoke-1 spoke-2; do mc1 env MILVUS_HOST=milvus-dcdr-$dc.demo.svc.slice.local milvus-cli missing; done
acknowledged 247, present 247, missing:
none
acknowledged 247, present 247, missing:
none
```

Switch back the same way (`dr.kubedb.com/switchover-to=spoke-2`). In the tests of this guide, switchovers reached `Steady` in 26-35 s.

> **Note:** A client connection opened before the switchover stays on the old data center and gets `REPLICATE_VIOLATION`, which is not retried by the Milvus SDKs. Make the application open a new connection when it gets this error.

### Abort a switchover

A switchover waits until the target is a reachable standby within `maxFailoverLagSeconds`. Until the old primary has been demoted, you can abort it:

```bash
$ kubectl --kubeconfig $HUB -n demo annotate milvus milvus-dcdr dr.kubedb.com/switchover-abort=true --overwrite
```

KubeDB reopens the active data center for writes, leaves the Lease where it is, removes the switchover annotations and logs `SwitchoverAborted`. Once the old primary has been demoted, the switchover only rolls forward. A switchover that has not demoted the primary 10 minutes after it started aborts by itself; set `dr.kubedb.com/switchover-timeout` (a Go duration such as `5m`) to change the deadline.

### Switchover settings

All are annotations on the Milvus object:

| Annotation | Meaning | Default |
|---|---|---|
| `dr.kubedb.com/switchover-to` | Target data center; setting it starts the switchover | - |
| `dr.kubedb.com/switchover-abort` | `true` aborts the switchover before the primary is demoted | - |
| `dr.kubedb.com/switchover-timeout` | Abort deadline, from the start of the switchover | `10m` |

`dr.kubedb.com/switchover-started` and `dr.kubedb.com/switchover-drained` are set by KubeDB. Do not set or edit them.

## Unplanned failover

The failover Lease decides which data center may take writes. How it moves depends on what was lost.

### The active data center is lost

When the whole active data center stops (power, network, or its cluster), its dr-controlplane agent stops renewing `primary-dc-milvus-dcdr`, and the other Member data center's agent takes the Lease after the 45 s lease duration. Nothing needs to be done:

1. The Lease moves; the markers in every cluster name the new holder.
2. KubeDB force promotes the surviving data center's Milvus to primary, if its last observed lag was within `maxFailoverLagSeconds` (default 30 s).
3. The DC-DR agent of the surviving data center opens it for writes and labels its Milvus pod active, so `milvus-dcdr.demo.svc.slice.local` points to it.

In a test where the VM of the active data center was stopped, the Lease moved 60 s after the data center was last seen, the survivor was promoted 41 s later, and writes through the slice name failed for 129 s in all. No acknowledged write was lost: the standby was 0 s behind. When the VM came back, its data center was rebuilt as a standby by itself (see below).

### The active data center's Milvus is lost, the data center is alive

If only the Milvus of the active data center fails (for example its meta etcd or its object storage is down), the data center's agent keeps renewing the Lease, because the Lease tracks the health of the data center, not of the database. KubeDB reports the data center as unreachable (`replicationRole: Unknown`, phase `Degraded`), but it does not move the Lease by itself. Decide, then hand the Lease to the other data center by annotating it on the hub:

```bash
$ kubectl --kubeconfig $HUB -n dc-failover annotate lease primary-dc-milvus-dcdr dr.open-cluster-management.io/handoff-to=spoke-1
lease.coordination.k8s.io/primary-dc-milvus-dcdr annotated
```

> **Warning:** A handoff moves **every database in the failover scope**, and writes that the lost Milvus acknowledged but had not replicated are lost. Do not stop a data center's dr-controlplane agent to force a failover: one agent serves every scope of its data center.

To rehearse this, stop the meta etcd of the active data center (here `spoke-2`), wait until the status shows it `Unknown`, and hand the Lease over:

```bash
$ kubectl --kubeconfig $S2 -n demo scale sts milvus-dcdr-etcd-spoke-2 --replicas=0
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{range .status.disasterRecovery.dataCenters[*]}{.clusterName} {.replicationRole}{"\n"}{end}'
spoke-1 Standby
spoke-2 Unknown
$ kubectl --kubeconfig $HUB -n dc-failover annotate lease primary-dc-milvus-dcdr dr.open-cluster-management.io/handoff-to=spoke-1
```

Observed sequence:

| Time | Event |
|---|---|
| 08:46:52 | meta etcd of `spoke-2` stopped |
| 08:47:19 | last write acknowledged by `spoke-2` (its write-ahead log is on the object storage, so it kept accepting writes for a while) |
| 08:47:26 | `Critical Degraded`, `spoke-2` `Unknown` |
| 08:50:44 | `handoff-to=spoke-1` set |
| 08:50:56 | Lease on `spoke-1`; the annotation clears itself |
| 08:51:35 | `spoke-1` force promoted (provisioner log: `spoke-1 was force promoted; spoke-2 must be rebuilt before it can follow it`) |
| 08:52:02 | writes through the slice name succeed again (78 s after the handoff) |

The promotion is recorded in the status:

```bash
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{.status.disasterRecovery.promotion.dc} forced={.status.disasterRecovery.promotion.forced} from={.status.disasterRecovery.promotion.from} lastSeen={.status.disasterRecovery.promotion.fromLastSeenAt}{"\n"}'
spoke-1 forced=true from=spoke-2 lastSeen=2026-12-06T08:47:10Z
```

While the lost data center is down there is no second copy: the status is `Degraded` and `protected` is `false`.

### Bound the data loss of a failover

`spec.disasterRecovery.maxFailoverLagSeconds` (default `30`) is the largest last observed lag with which a standby is force promoted without asking. When the standby was further behind, or its lag is unknown, the promotion waits, and `status.disasterRecovery.message` says why. To accept the loss and let the failover proceed:

```bash
$ kubectl --kubeconfig $HUB -n demo annotate milvus milvus-dcdr dr.kubedb.com/accept-failover-data-loss=true
```

KubeDB removes the annotation once the failover it allowed has completed.

## Rebuild of the old primary

An old primary that comes back after a forced promotion may hold writes that the new primary never received. It cannot simply follow the new primary, so KubeDB rebuilds it:

1. It reads the old primary's write-ahead log after the last position the new primary received (`status.disasterRecovery.promotion.salvageCheckpoints`) and counts the client writes there.
2. If there are none, or their span is within `maxRebuildLossSeconds` (default `0`), the rebuild starts by itself. Otherwise it waits, `protected` stays `false`, and `protectionMessage` names the loss, for example:

   ```
   spoke-2 needs a rebuild (it was the primary before a forced promotion) that discards 3 unreplicated writes over 7m3s, over the 0s budget; set dr.kubedb.com/accept-rebuild-data-loss=true to accept
   ```

3. The rebuild stops the old primary's Milvus, wipes its data center (its meta etcd keys and its object storage path, `<rootPath>/<dc>` for a shared object storage), starts it empty, seeds it from a backup of the new primary, and attaches it as a standby. Its steps are reported in `status.disasterRecovery.rebuild.step`: `Stopping`, `Wiping`, `Starting`, `Linking`, `Seeding`, `Resuming`.

To accept a held loss, for example after you have checked or saved the writes that only the old primary has:

```bash
$ kubectl --kubeconfig $HUB -n demo annotate milvus milvus-dcdr dr.kubedb.com/accept-rebuild-data-loss=true
```

To keep a data center from being rebuilt for now, for example to inspect its data first, set `dr.kubedb.com/rebuild-hold=<dc>` (or `true` for any data center); remove it to let the rebuild start.

### Rebuild a standby on request

A standby can stop following the active data center for good, for example when Milvus itself refuses the replicated writes. The signs are a lag that keeps growing in `status.disasterRecovery` while every pod is healthy, and that does not shrink after the standby's pods restart. Ask KubeDB to rebuild that data center:

```bash
$ kubectl --kubeconfig $HUB -n demo annotate milvus milvus-dcdr dr.kubedb.com/reseed=spoke-1
```

It runs the steps above: the standby's data is wiped and seeded again from the active data center, which keeps serving reads and writes. Until it is done, `protected` is `false`, so do not start a switchover. `dr.kubedb.com/rebuild-hold` still applies. KubeDB removes the annotation when the rebuild is complete, and it ignores and removes a value that does not name a standby, so the active data center is never wiped this way.

Observed with Milvus 3.0.7 and a standby that had missed 4076 of 7289 writes: the rebuild took 7 minutes and the database was protected again after 9; both data centers then had all 7289.

Observed after the handoff above, when the meta etcd of `spoke-2` was started again at 08:52:11. The gate held: `spoke-2` had acknowledged a write at 08:47:19 that `spoke-1` never received. Once accepted:

| Time | Status |
|---|---|
| 09:03:34 | `accept-rebuild-data-loss=true` set |
| 09:03:49 | `Rebuilding`, step `Stopping` |
| 09:04:14 | `Wiping` |
| 09:05:00 | `Starting` |
| 09:05:31 | `Linking` |
| 09:06:02 | `Seeding` |
| 09:07:18 | `Resuming`, `spoke-2` `Standby` |
| 09:08:09 | `Steady active=spoke-1 protected=true`; the annotation is removed |

On the way back (losing `spoke-1`, which was then active, with the standby 0 s behind) the old primary held no unreplicated write, and the rebuild started by itself 11 s after it was reachable again; it was `Steady` and protected 4 minutes later. No acknowledged write was lost in that leg.

Both data centers then have the same rows:

```bash
$ for dc in spoke-1 spoke-2; do mc1 env MILVUS_HOST=milvus-dcdr-$dc.demo.svc.slice.local milvus-cli count; done
1644
1644
```

## Failback

After a failover and the rebuild, the old data center is a standby again. When the database is `Ready`, `Steady` and `protected`, move the writes back, if you want to, with a [planned switchover](#planned-switchover):

```bash
$ kubectl --kubeconfig $HUB -n demo annotate milvus milvus-dcdr dr.kubedb.com/switchover-to=<original-dc> --overwrite
```

## Troubleshooting

Read these in order; the first one that disagrees shows the broken layer:

1. The Lease on the hub: `kubectl --kubeconfig $HUB -n dc-failover get lease primary-dc-milvus-dcdr`.
2. The marker on each cluster: `kubectl --kubeconfig <cluster> -n dc-failover get cm primary-dc-milvus-dcdr -o jsonpath='{.data}'`.
3. The Milvus status: `status.disasterRecovery.activeDC`, each data center's `replicationRole` and `reachable`, and `status.disasterRecovery.message` while an operation waits.
4. The pods: only the active data center's Milvus pod (Standalone) or proxy pods (Distributed) carry `dr.kubedb.com/active=true`, in all clusters together.
5. The provisioner log on the hub. Every DC-DR step of a Milvus is logged with a `reason`: `SwitchedOver`, `SwitchoverAborted`, `Promoted`, `RebuildStarted`, `Rebuilt`.

```bash
$ kubectl --kubeconfig $HUB -n kubedb logs sts/kubedb-kubedb-provisioner -c operator --since=1h | grep 'DC-DR Milvus' | grep 'demo/milvus-dcdr'
```

A rebuild that stays at one step shows why in `status.disasterRecovery.rebuild.message`. Its Jobs run on the hub and are named `<db>-<dc>-dcdr-<step>`:

```bash
$ kubectl --kubeconfig $HUB -n demo get milvus milvus-dcdr -o jsonpath='{.status.disasterRecovery.rebuild}{"\n"}'
$ kubectl --kubeconfig $HUB -n demo get jobs,pods | grep dcdr-
$ kubectl --kubeconfig $HUB -n demo logs job/milvus-dcdr-spoke-2-dcdr-seed-create -c create
```

A failed seed pod is retried up to three times. If the Job has failed, fix the cause (usually a data center's Milvus or object storage that the hub cannot reach over the slice), then delete the Job; KubeDB creates it again.

## Cleaning up

```bash
kubectl --kubeconfig $S1 -n demo delete -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-client.yaml
```

To delete `milvus-dcdr`, see [Teardown](/docs/guides/milvus/distributed/teardown/index.md).

## Next Steps

- [Teardown](/docs/guides/milvus/distributed/teardown/index.md).
