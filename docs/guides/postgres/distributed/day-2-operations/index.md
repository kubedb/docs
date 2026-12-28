---
title: Day-2 Operations on a DC-DR Postgres
menu:
  docs_{{ .version }}:
    identifier: guides-postgres-distributed-day-2-operations
    name: Day-2 Operations
    parent: guides-postgres-distributed
    weight: 65
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Day-2 Operations on a DC-DR Postgres

The PostgresOpsRequests you use on a single-cluster Postgres work on a DC-DR Postgres too, with the same YAML. A few roll the pods in a different order, and some requests are refused before anything restarts. This page shows what is different, with an example of each request on `pg-docs`.

> **Note:** YAML files used in this tutorial are stored in [docs/guides/postgres/distributed/day-2-operations/yamls](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls) directory of [kubedb/docs](https://github.com/kubedb/docs) repository.

## Before You Begin

- Provision `pg-docs` as in [Provision a DC-DR Postgres](/docs/guides/postgres/distributed/provision/index.md).
- Run one request at a time, and only when the database is `Ready`, `Steady` and `protected` (see [Check before you start](/docs/guides/postgres/distributed/switchover-failover/index.md#check-before-you-start)).
- Set `spec.timeout` on every request. A step that runs past it fails the request, and the database and its backups are resumed. A major `UpdateVersion` is the exception: it never fails on `spec.timeout`, it keeps waiting (see [Update version](/docs/guides/postgres/distributed/update-version/index.md#step-3-allow-the-re-seeds-on-each-spoke)).

```bash
export HUB=~/dcdr/hub.kubeconfig S1=~/dcdr/spoke-1.kubeconfig S2=~/dcdr/spoke-2.kubeconfig
```

## At a glance

| Ops request | On DC-DR | What is different |
|---|---|---|
| [Restart](#restart) | Works differently | Standby data center first, then the active data center's standbys, then a hand-over of the primary. |
| [Reconfigure](#reconfigure) | Works as usual | The same roll as Restart when a restart is needed; a reload otherwise. |
| [Reconfigure that lowers a hot-standby limit](#lower-a-hot-standby-limit) | Works differently | The active primary restarts first, in place, then the normal roll. |
| [Reconfigure that lowers one limit and raises another](#refused-reconfigure-requests) | Refused | No restart order is safe for both. |
| [Reconfigure that lowers a limit and changes the config files](#refused-reconfigure-requests) | Refused | Lower first, then change the files. |
| [ReconfigureTLS](#reconfiguretls) | Works as usual | Certificates reach every data center. |
| [RotateAuth](#rotateauth) | Works as usual | The new password reaches every data center. |
| [VerticalScaling](#verticalscaling) | Works differently | Mode `Restart` only. |
| [VolumeExpansion](#volumeexpansion) | Works differently | Mode `Online` only. |
| [HorizontalScaling](/docs/guides/postgres/distributed/scaling/index.md) | Works differently | Per data center. |
| [UpdateVersion](/docs/guides/postgres/distributed/update-version/index.md) | Works differently | A major update needs manual steps. |
| [StorageMigration](#storagemigration) | Refused | Not supported on DC-DR yet. |

A refused request fails before anything is restarted: StorageMigration within seconds, a refused Reconfigure within about two minutes. Requests that restart pods step aside (fail) when a switchover or failover to another data center starts; apply them again once the database is `Steady`. See [Switchover and ops requests](/docs/guides/postgres/distributed/switchover-failover/index.md#switchover-and-ops-requests).

## Restart

A `Restart` restarts every data pod, one at a time, in an order that keeps the database writable:

1. the pods of the standby data center, the cross-DC streamer last;
2. the standbys of the active data center;
3. a hand-over of the primary to a restarted standby of the active data center, then the old primary.

Writes pause only for the hand-over, a few seconds. The arbiter pods are not restarted.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-restart
  namespace: demo
spec:
  type: Restart
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/restart.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-restart created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-restart
NAME              TYPE      STATUS       AGE
pg-docs-restart   Restart   Successful   9m54s
```

The request records each step as a condition. The order of a run where `spoke-2` was active:

```bash
$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-restart -o jsonpath='{range .status.conditions[*]}{.lastTransitionTime} {.type} {.message}{"\n"}{end}' | grep DCDRRestart
2026-11-29T05:11:51Z DCDRRestartActiveDC spoke-2
2026-11-29T05:13:11Z DCDRRestartPod--pg-docs-spoke-1-1 restarted and healthy
2026-11-29T05:13:16Z DCDRRestartHandover--spoke-1 pg-docs-spoke-1-0
2026-11-29T05:14:51Z DCDRRestartPod--pg-docs-spoke-1-0 restarted and healthy
2026-11-29T05:16:26Z DCDRRestartPod--pg-docs-spoke-2-1 restarted and healthy
2026-11-29T05:16:31Z DCDRRestartHandover--spoke-2 pg-docs-spoke-2-0
2026-11-29T05:18:01Z DCDRRestartPod--pg-docs-spoke-2-0 restarted and healthy
```

In this run, a writer that inserted a row every half second lost none of its 2130 acknowledged writes, and the longest gap between two successful writes was under 5 s, at the hand-over in `spoke-2`.

## Reconfigure

A `Reconfigure` works as on a single-cluster Postgres, with `applyConfig`, `configSecret` or `removeCustomConfig` (see [Reconfigure Postgres](/docs/guides/postgres/reconfigure/cluster.md)). KubeDB delivers the new configuration to every data center. When a setting needs a restart, the pods restart in the same order as a [Restart](#restart); otherwise the configuration is reloaded.

Raise `max_connections`:

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-raise-connections
  namespace: demo
spec:
  type: Reconfigure
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
  configuration:
    applyConfig:
      user.conf: |
        max_connections = 150
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/reconfigure-raise.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-raise-connections created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-raise-connections
NAME                        TYPE          STATUS       AGE
pg-docs-raise-connections   Reconfigure   Successful   9m
```

Check the value on every pod. Run it on each data center's cluster:

```bash
$ for p in pg-docs-spoke-1-0 pg-docs-spoke-1-1; do kubectl --kubeconfig $S1 -n demo exec $p -c postgres -- psql -U postgres -tAc "SELECT '$p', current_setting('max_connections')"; done
pg-docs-spoke-1-0|150
pg-docs-spoke-1-1|150
```

### Lower a hot-standby limit

A hot standby cannot start while its value of one of these settings is lower than the primary's:

- `max_connections`
- `max_worker_processes`
- `max_wal_senders`
- `max_prepared_transactions`
- `max_locks_per_transaction`

The usual order, standbys first, would therefore leave the first restarted standby unable to start. When a Reconfigure lowers one of them, KubeDB restarts the **active primary first**, in place: the pod stays up, the primary keeps its role and comes back with the lower value, and the standbys replay that change before they restart in the usual order. Writes pause once, for that restart.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-lower-connections
  namespace: demo
spec:
  type: Reconfigure
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
  configuration:
    applyConfig:
      user.conf: |
        max_connections = 120
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/reconfigure-lower.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-lower-connections created
```

The request records what it lowered and which pod it restarted first:

```bash
$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-lower-connections -o jsonpath='{range .status.conditions[*]}{.type} {.message}{"\n"}{end}' | grep -E 'DCDRLowered|DCDRPrimary'
DCDRLoweredHotStandbyParams max_connections 150->120
DCDRPrimaryFirstRestart pg-docs-spoke-2-0 2026-11-29 05:26:50.446562+00
DCDRPrimaryRestartedFirst Restarted the active primary first where the change lowers a hot-standby parameter
```

> **Note:** In this run, writes paused once for 29 s, while the primary restarted, and no acknowledged write was lost. Raising a value, or changing any other setting, needs no extra restart.

### Refused Reconfigure requests

Two combinations are refused. The request fails after about one to two minutes, once the new configuration has reached the data centers, and no pod is restarted:

- **Lowering one hot-standby limit and raising another in the same request.** Neither restart order is safe for both. Submit two Reconfigures:

  ```
  this Reconfigure lowers max_connections 120->100 and raises max_worker_processes 8->16 on a DC-DR Postgres; no restart order is safe for both, so submit the lowering and the raising as two Reconfigure requests
  ```

- **Lowering a hot-standby limit while changing which configuration files are mounted.** That is the first custom configuration of the database, `removeCustomConfig`, or a new set of keys. The in-place restart of the primary keeps the files it already mounts, so it cannot pick up the lower value:

  ```
  this Reconfigure lowers max_connections 120->100 and also changes which configuration files are mounted (the first custom configuration, removeCustomConfig, or a different set of keys); on a DC-DR Postgres submit the lowering first as an applyConfig with the lower values, then the mount change in a second Reconfigure
  ```

  To remove a custom configuration that set `max_connections = 120`, first lower the value to the default with `applyConfig`, then remove the configuration:

  ```bash
  $ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/reconfigure-lower-to-default.yaml
  postgresopsrequest.ops.kubedb.com/pg-docs-lower-to-default created

  # wait until it is Successful, then
  $ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/reconfigure-remove.yaml
  postgresopsrequest.ops.kubedb.com/pg-docs-remove-config created
  ```

The configuration of a refused request is rolled back. It can stay mounted in the pods for about a minute after the request fails, until the rollback reaches the spokes, so do not restart pods by hand in that minute.

## ReconfigureTLS

`ReconfigureTLS` adds, rotates or removes TLS as on a single-cluster Postgres (see [Reconfigure TLS](/docs/guides/postgres/reconfigure-tls/overview.md)). cert-manager runs on the hub and issues the certificates there; KubeDB delivers them to every data center before any pod restarts.

> **Note:** TLS changes the certificates that the pods use to talk to each other, so a restarted pod cannot rejoin the pods that still run the old setting. ReconfigureTLS therefore restarts every pod one at a time, the arbiters included, **without a hand-over**: writes pause while the primary restarts. In testing, that was about one minute, for adding and for removing TLS. Plan it for a maintenance window.

Create a CA and an Issuer on the hub:

```bash
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ca.key -out ca.crt -subj "/CN=postgres/O=kubedb"
$ kubectl --kubeconfig $HUB -n demo create secret tls pg-docs-ca --cert=ca.crt --key=ca.key
secret/pg-docs-ca created
```

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: pg-docs-ca-issuer
  namespace: demo
spec:
  ca:
    secretName: pg-docs-ca
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/issuer.yaml
issuer.cert-manager.io/pg-docs-ca-issuer created
```

Add TLS:

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-add-tls
  namespace: demo
spec:
  type: ReconfigureTLS
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
  tls:
    sslMode: require
    clientAuthMode: md5
    issuerRef:
      apiGroup: cert-manager.io
      kind: Issuer
      name: pg-docs-ca-issuer
    certificates:
    - alias: server
      subject:
        organizations:
        - kubedb
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/reconfigure-tls-add.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-add-tls created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-add-tls
NAME              TYPE             STATUS       AGE
pg-docs-add-tls   ReconfigureTLS   Successful   9m
```

The request reports `TLSDeliveredToDataCenters` before it restarts anything. Every data pod now serves TLS:

```bash
$ for p in pg-docs-spoke-2-0 pg-docs-spoke-2-1; do kubectl --kubeconfig $S2 -n demo exec $p -c postgres -- psql -U postgres -tAc "SELECT '$p', current_setting('ssl')"; done
pg-docs-spoke-2-0|on
pg-docs-spoke-2-1|on
```

Remove TLS with `tls.remove: true` ([reconfigure-tls-remove.yaml](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/reconfigure-tls-remove.yaml)). KubeDB also clears the TLS fields of the database's AppBinding, so backups keep working without TLS.

## RotateAuth

`RotateAuth` replaces the password of the database's auth Secret `<db>-auth`, either with a generated one or with one you provide, as on a single-cluster Postgres (see [Rotate authentication](/docs/guides/postgres/rotate-authentication/rotateauth.md)). KubeDB delivers the new Secret to every data center.

> **Note:** Until every pod has the new password, the pods that have it reject the ones that do not. RotateAuth therefore restarts every pod one at a time, the arbiters included, **without a hand-over**, like ReconfigureTLS: writes pause while the primary restarts, about one minute in testing.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-rotate-auth
  namespace: demo
spec:
  type: RotateAuth
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/rotate-auth.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-rotate-auth created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-rotate-auth
NAME                  TYPE         STATUS       AGE
pg-docs-rotate-auth   RotateAuth   Successful   10m
```

Applications must use the new password. A client that read the Secret when it started, such as `psql-client`, which takes `PGPASSWORD` from it, keeps the old one and fails with `password authentication failed` once the primary has restarted. Restart such clients after the request:

```bash
$ kubectl --kubeconfig $S1 -n demo delete pod psql-client
$ kubectl --kubeconfig $S1 apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/provision/yamls/psql-client.yaml
```

## VerticalScaling

`VerticalScaling` changes the resources of the `postgres` container (and of the coordinator, the exporter or the arbiter, as on a single-cluster Postgres; see [Vertical scaling](/docs/guides/postgres/scaling/vertical-scaling/overview/index.md)). On a DC-DR database it restarts the pods in the same order as a [Restart](#restart). Only the default `mode: Restart` works: `mode: InPlace` is refused, and so is `verticalScaling.arbiter` on a database that has no per data center arbiter.

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-vertical-scaling
  namespace: demo
spec:
  type: VerticalScaling
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
  verticalScaling:
    postgres:
      resources:
        requests:
          cpu: 300m
          memory: 640Mi
        limits:
          memory: 1Gi
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/vertical-scaling.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-vertical-scaling created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-vertical-scaling
NAME                       TYPE              STATUS       AGE
pg-docs-vertical-scaling   VerticalScaling   Successful   9m
```

Every data pod, in both data centers, runs with the new requests:

```bash
$ kubectl --kubeconfig $S1 -n demo get pods -l app.kubernetes.io/instance=pg-docs -o jsonpath='{range .items[*]}{.metadata.name} {.spec.containers[?(@.name=="postgres")].resources.requests}{"\n"}{end}'
pg-docs-spoke-1-0 {"cpu":"300m","memory":"640Mi"}
pg-docs-spoke-1-1 {"cpu":"300m","memory":"640Mi"}
pg-docs-spoke-1-arbiter-0
```

## VolumeExpansion

`VolumeExpansion` grows the data volume of every data pod in both data centers. Only `mode: Online` works on a DC-DR database; `Offline` is refused, and so is `volumeExpansion.arbiter` on a database that has no per data center arbiter.

The StorageClass of the database must allow volume expansion in **every** data center (`allowVolumeExpansion: true`). Check it on each spoke:

```bash
$ kubectl --kubeconfig $S1 get storageclass -o custom-columns=NAME:.metadata.name,EXPANSION:.allowVolumeExpansion
NAME              EXPANSION
local-path        <none>
longhorn          true
longhorn-static   true
```

`pg-docs` uses the default `local-path` class, which cannot expand. The outputs below come from a DC-DR database on `longhorn` with a 2 GiB volume that was grown to 3 GiB, shown with the names of `pg-docs`. For `pg-docs`, request more than its 20 GiB, as the YAML does:

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: PostgresOpsRequest
metadata:
  name: pg-docs-volume-expansion
  namespace: demo
spec:
  type: VolumeExpansion
  databaseRef:
    name: pg-docs
  timeout: 30m
  apply: IfReady
  volumeExpansion:
    mode: Online
    postgres: 25Gi
```

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/volume-expansion.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-volume-expansion created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-volume-expansion
NAME                       TYPE              STATUS       AGE
pg-docs-volume-expansion   VolumeExpansion   Successful   8m15s
```

Every data volume, in both data centers, has the new size:

```bash
$ kubectl --kubeconfig $S1 -n demo get pvc -o custom-columns=NAME:.metadata.name,SIZE:.status.capacity.storage | grep -E 'NAME|^data-pg-docs-spoke'
NAME                     SIZE
data-pg-docs-spoke-1-0   3Gi
data-pg-docs-spoke-1-1   3Gi
```

## StorageMigration

`StorageMigration` moves a database to another StorageClass by deleting and re-creating its PetSets. On a DC-DR database that would delete the PetSets in every data center at once, so it is refused. The request fails at once, with the condition `DCDRRequestRefused`, and nothing is paused or restarted:

```bash
$ kubectl --kubeconfig $HUB apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/postgres/distributed/day-2-operations/yamls/storage-migration.yaml
postgresopsrequest.ops.kubedb.com/pg-docs-storage-migration created

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-storage-migration
NAME                        TYPE               STATUS   AGE
pg-docs-storage-migration   StorageMigration   Failed   1s

$ kubectl --kubeconfig $HUB -n demo get pgops pg-docs-storage-migration -o jsonpath='{.status.conditions[?(@.type=="DCDRRequestRefused")].message}{"\n"}'
StorageMigration is not supported for a DC-DR distributed Postgres yet: it would delete the database's PetSets in every data center
```

As on a single-cluster Postgres, the webhook first requires `spec.timeout` on the request and a `spec.storage.storageClassName` on the database.

## Cleaning up

Keep `pg-docs` for the next pages. To delete it, see [Teardown](/docs/guides/postgres/distributed/teardown/index.md#delete-a-dc-dr-database).

## Next Steps

- [Horizontal scaling](/docs/guides/postgres/distributed/scaling/index.md).
- [Backup, archiving and PITR](/docs/guides/postgres/distributed/backup/index.md).
