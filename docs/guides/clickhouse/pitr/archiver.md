---
title: Continuous Archiving and Point-in-time Recovery
menu:
  docs_{{ .version }}:
    identifier: pitr-clickhouse-archiver
    name: Overview
    parent: pitr-clickhouse
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# KubeDB ClickHouse - Continuous Archiving and Point-in-time Recovery

Here, we will show you how to use KubeDB to continuously archive a `ClickHouse` database and restore it to a specific point in time.

## Before You Begin

At first, you need to have a Kubernetes cluster, and the `kubectl` command-line tool must be configured to communicate with your cluster. If you do not already have a cluster, you can create one by using [kind](https://kind.sigs.k8s.io/docs/user/quick-start/).

Now,
- install `KubeDB` operator in your cluster following the steps [here](/docs/setup/README.md).
- install `KubeStash` operator in your cluster following the steps [here](https://kubestash.com/docs/latest/setup/install/kubestash).

To keep things isolated, this tutorial uses a separate namespace called `demo` throughout this tutorial.

```bash
$ kubectl create ns demo
namespace/demo created
```
> Note: The yaml files used in this tutorial are stored in [docs/guides/clickhouse/pitr/examples](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/clickhouse/pitr/examples) folder in GitHub repository [kubedb/docs](https://github.com/kubedb/docs).

## Continuous Archiving

Continuous archiving involves taking a periodic full backup of the `ClickHouse` cluster and, in between full backups, continuously archiving the incremental changes. Alongside the data, KubeDB also backs up the database manifests: the `ClickHouse` CR, its auth secret, the `ClickHouseArchiver`, and the init script `ConfigMap` if there is one. A restore can then recreate them, so the restored database gets the original credentials. To ensure continuous archiving to a remote location we need to prepare a `BackupStorage`, a `RetentionPolicy`, and a `ClickHouseArchiver` for the KubeDB managed `ClickHouse` database.

### Prepare Backend

We are going to store our backed up data into an `S3` bucket. We have to create a `Secret` with necessary credentials and a `BackupStorage` CR to use this backend. If you want to use a different backend, please read the respective backend configuration doc from [here](https://kubestash.com/docs/latest/guides/backends/overview/).

> **Note:** ClickHouse currently supports `S3`, `Azure Blob Storage`, and `Google Cloud Storage` (via S3 compatibility mode) as backup storage backends.

**Create Secret:**

Let's create a secret called `s3-secret` with access credentials to our desired S3 bucket,

```bash
$ echo -n '<your-aws-access-key-id-here>' > AWS_ACCESS_KEY_ID
$ echo -n '<your-aws-secret-access-key-here>' > AWS_SECRET_ACCESS_KEY
$ kubectl create secret generic -n demo s3-secret \
    --from-file=./AWS_ACCESS_KEY_ID \
    --from-file=./AWS_SECRET_ACCESS_KEY
secret/s3-secret created
```

**Create BackupStorage:**

Now, create a `BackupStorage` that references this secret. Below is the YAML of the `BackupStorage` CR we are going to create,

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: BackupStorage
metadata:
  name: s3-storage
  namespace: demo
spec:
  storage:
    provider: s3
    s3:
      bucket: kubestash
      prefix: clickhouse-pitr
      secretName: s3-secret
      region: us-east-2
      endpoint: https://s3.us-east-2.amazonaws.com
  usagePolicy:
    allowedNamespaces:
      from: All
  default: true
  deletionPolicy: Delete
```

Let's create the BackupStorage we have shown above,

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/clickhouse/pitr/examples/backupstorage.yaml
backupstorage.storage.kubestash.com/s3-storage created
```

**Create RetentionPolicy:**

Now, let's create a `RetentionPolicy` to specify how the old Snapshots should be cleaned up.

Below is the YAML of the `RetentionPolicy` object that we are going to create,

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: RetentionPolicy
metadata:
  name: demo-retention
  namespace: demo
spec:
  default: true
  failedSnapshots:
    last: 2
  successfulSnapshots:
    last: 2
  usagePolicy:
    allowedNamespaces:
      from: All
```

Let's create the above `RetentionPolicy`,

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/clickhouse/pitr/examples/retentionpolicy.yaml
retentionpolicy.storage.kubestash.com/demo-retention created
```

**Create Encryption Secret**

Let's create a secret called `encrypt-secret` with the `Restic` password,

```bash
$ echo -n 'changeit' > RESTIC_PASSWORD
$ kubectl create secret generic -n demo encrypt-secret \
    --from-file=./RESTIC_PASSWORD
secret/encrypt-secret created
```

**Create ClickHouseArchiver CR:**

`ClickHouseArchiver` is a CR provided by KubeDB for managing the continuous archiving (periodic full backup plus incremental backups) and the manifest backup of `ClickHouse` databases.

```yaml
apiVersion: archiver.kubedb.com/v1alpha1
kind: ClickHouseArchiver
metadata:
  name: sample-clickhouse-archiver
  namespace: demo
spec:
  pause: false
  databases:
    namespaces:
      from: Selector
      selector:
        matchLabels:
          kubernetes.io/metadata.name: demo
    selector:
      matchLabels:
        archiver: "true"
  retentionPolicy:
    name: demo-retention
    namespace: demo
  encryptionSecret:
    name: "encrypt-secret"
    namespace: "demo"
  fullBackup:
    driver: "ClickHouseBackup"
    scheduler:
      successfulJobsHistoryLimit: 1
      failedJobsHistoryLimit: 1
      schedule: "*/30 * * * *"
    sessionHistoryLimit: 2
  manifestBackup:
    scheduler:
      successfulJobsHistoryLimit: 1
      failedJobsHistoryLimit: 1
      schedule: "*/30 * * * *"
    sessionHistoryLimit: 2
  backupStorage:
    ref:
      name: "s3-storage"
      namespace: "demo"
```

Let's create the above `ClickHouseArchiver`,

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/clickhouse/pitr/examples/sample-clickhouse-archiver.yaml
clickhousearchiver.archiver.kubedb.com/sample-clickhouse-archiver created
```

Here,
- `spec.databases.namespaces` and `spec.databases.selector` select the target `ClickHouse` databases this archiver applies to (by namespace and label). A `ClickHouse` CR can alternatively (or additionally) reference an archiver directly via its own `spec.archiver.ref` field, as shown below.
- `spec.fullBackup.scheduler.schedule` specifies how often a new full backup is taken. In between full backups, KubeStash continuously archives incremental changes into the same repository.
- `spec.manifestBackup` adds a separate manifest backup session. It runs on its own schedule, set by `spec.manifestBackup.scheduler.schedule` (every 30 minutes here), and stores the manifests in a separate repository named `<ClickHouse-name>-manifest` (here, `sample-clickhouse-manifest`). Each full backup also keeps a copy of the manifests in its snapshot, so this section is optional. Use it to back up the manifests on a different schedule from the data, in a repository of their own.
- `spec.backupStorage.ref` and `spec.retentionPolicy` reuse the `BackupStorage` and `RetentionPolicy` we created earlier.

> The `KubeDB` provisioner uses `KubeStash` for the periodic full backup and a `sidekick` container for continuous incremental archiving of `ClickHouse` databases, both using the `ClickHouseBackup` driver, which runs ClickHouse's native [`BACKUP`](https://clickhouse.com/docs/operations/backup) command. Incremental backups are taken with the native `BACKUP` command using the latest full backup as the `base_backup`, and the data is restored with the native `RESTORE` command.

### Deploy Sample ClickHouse Database

Below is the YAML of a sample `ClickHouse` CR that we are going to create for this tutorial. Notice the `archiver: "true"` label (matched by the `ClickHouseArchiver`'s `spec.databases.selector`) and the explicit `spec.archiver.ref` pointing to the `ClickHouseArchiver` we created above:

```yaml
apiVersion: kubedb.com/v1alpha2
kind: ClickHouse
metadata:
  name: sample-clickhouse
  namespace: demo
  labels:
    archiver: "true"
spec:
  version: 25.7.1
  archiver:
    ref:
      name: sample-clickhouse-archiver
      namespace: demo
  clusterTopology:
    clickHouseKeeper:
      externallyManaged: false
      spec:
        replicas: 3
        storage:
          storageClassName: "local-path"
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 1Gi
    cluster:
      name: appscode-cluster
      shards: 2
      replicas: 2
      podTemplate:
        spec:
          containers:
            - name: clickhouse
              resources:
                limits:
                  memory: 4Gi
                requests:
                  cpu: 1
                  memory: 2Gi
          initContainers:
            - name: clickhouse-init
              resources:
                limits:
                  memory: 1Gi
                requests:
                  cpu: 500m
                  memory: 512Mi
      storage:
        storageClassName: "local-path"
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
  deletionPolicy: WipeOut
```

Create the above `ClickHouse` CR,

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/clickhouse/pitr/examples/sample-clickhouse.yaml
clickhouse.kubedb.com/sample-clickhouse created
```

Wait until the database goes into `Ready` state,

```bash
$ kubectl get clickhouse -n demo sample-clickhouse
NAME                VERSION   STATUS   AGE
sample-clickhouse   25.7.1    Ready    61s
```

### Insert Initial Data

Since `sample-clickhouse` is deployed with a `clusterTopology`, we create a `ReplicatedMergeTree` table (replicated within a shard via `ClickHouseKeeper`) together with a `Distributed` table on top of it (to read across both shards) — a plain `MergeTree` table would live on a single node only and wouldn't exercise the cluster at all.

```bash
$ kubectl get secret -n demo sample-clickhouse-auth -o jsonpath='{.data.username}' | base64 -d
admin⏎

$ kubectl get secret -n demo sample-clickhouse-auth -o jsonpath='{.data.password}' | base64 -d
psL)PHO!)ryZEcoX⏎

$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) CREATE DATABASE IF NOT EXISTS demo_db ON CLUSTER '{cluster}';

:) CREATE TABLE demo_db.users ON CLUSTER '{cluster}'
   (
       id UInt64,
       name String,
       shard_id UInt8
   )
   ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/demo_db/users', '{replica}')
   ORDER BY id;

:) CREATE TABLE demo_db.users_dist ON CLUSTER '{cluster}' AS demo_db.users
   ENGINE = Distributed('{cluster}', demo_db, users, rand());

:) exit
```

To control exactly which shard each row lives on, we insert directly into the local `demo_db.users` table of one replica of each shard; `ReplicatedMergeTree` then replicates the rows to the other replica of that shard.

Let's exec into the first replica of shard `0` and insert the rows of shard `0`,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (1, 'Alice_shard0', 0), (2, 'Bob_shard0', 0);

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name─────────┬─shard_id─┐
1. │  1 │ Alice_shard0 │        0 │
2. │  2 │ Bob_shard0   │        0 │
   └────┴──────────────┴──────────┘

:) exit
```

Now, exec into the first replica of shard `1` and insert the rows of shard `1`,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (3, 'Charlie_shard1', 1), (4, 'David_shard1', 1);

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name───────────┬─shard_id─┐
1. │  3 │ Charlie_shard1 │        1 │
2. │  4 │ David_shard1   │        1 │
   └────┴────────────────┴──────────┘

:) exit
```

Let's verify that the rows have been replicated to the second replica of each shard,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-1 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name─────────┬─shard_id─┐
1. │  1 │ Alice_shard0 │        0 │
2. │  2 │ Bob_shard0   │        0 │
   └────┴──────────────┴──────────┘

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-1 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name───────────┬─shard_id─┐
1. │  3 │ Charlie_shard1 │        1 │
2. │  4 │ David_shard1   │        1 │
   └────┴────────────────┴──────────┘

:) exit
```

And through the `Distributed` table, which returns the rows from both shards,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users_dist ORDER BY id;

   ┌─id─┬─name───────────┬─shard_id─┐
1. │  1 │ Alice_shard0   │        0 │
2. │  2 │ Bob_shard0     │        0 │
3. │  3 │ Charlie_shard1 │        1 │
4. │  4 │ David_shard1   │        1 │
   └────┴────────────────┴──────────┘

:) exit
```

### Verify Backup Setup Successful

If everything goes well, the KubeDB provisioner will create a `BackupConfiguration` for the database, and its phase should be `Ready`. The `Ready` phase indicates that the backup setup is successful.

```bash
$ kubectl get backupconfiguration -n demo
NAME                         PHASE   PAUSED   AGE
sample-clickhouse-archiver   Ready            15m
```

**Verify BackupSession:**

KubeStash triggers an instant full backup and an instant manifest backup as soon as the `BackupConfiguration` is ready. After that, full backups follow `spec.fullBackup.scheduler.schedule` and manifest backups follow `spec.manifestBackup.scheduler.schedule` (both every 30 minutes here). Incremental backups are taken continuously in between.

> **Note:** You can also trigger a full backup manually at any time, but we are not doing that here. In this tutorial, we simply rely on the instant backup, the full backup schedule and the continuous incremental backups.

```bash
$ kubectl get backupsession -n demo
NAME                                                    INVOKER-TYPE          INVOKER-NAME                 PHASE       DURATION   AGE
sample-clickhouse-archiver-full-backup-1795944415       BackupConfiguration   sample-clickhouse-archiver   Succeeded   1m11s      3m45s
sample-clickhouse-archiver-full-backup-1795944600       BackupConfiguration   sample-clickhouse-archiver   Succeeded   59s        60s
sample-clickhouse-archiver-manifest-backup-1795944415   BackupConfiguration   sample-clickhouse-archiver   Succeeded   29s        3m45s
sample-clickhouse-archiver-manifest-backup-1795944600   BackupConfiguration   sample-clickhouse-archiver   Succeeded   27s        60s
```

Here, the `*-1795944415` sessions are the instant full and manifest backups taken right after the `BackupConfiguration` became ready, and the `*-1795944600` sessions were taken by the `*/30 * * * *` schedules.

**Verify Repository:**

The archiver creates two repositories: `sample-clickhouse-full` for the full and incremental backups, and `sample-clickhouse-manifest` for the manifest backups.

```bash
$ kubectl get repository -n demo
NAME                         INTEGRITY   SNAPSHOT-COUNT   SIZE        PHASE   LAST-SUCCESSFUL-BACKUP   AGE
sample-clickhouse-full       true        2                3.560 KiB   Ready   59s                      4m5s
sample-clickhouse-manifest   true        2                3.562 KiB   Ready   60s                      3m55s
```

**Verify Snapshot:**

```bash
$ kubectl get snapshots -n demo -l=kubestash.com/repo-name=sample-clickhouse-full
NAME                                                              REPOSITORY               SESSION       SNAPSHOT-TIME          DELETION-POLICY   PHASE       AGE
sample-clickhouse-full-sample-clarchiver-full-backup-1795944415   sample-clickhouse-full   full-backup   2026-11-29T09:27:15Z   Delete            Succeeded   3m45s
sample-clickhouse-full-sample-clarchiver-full-backup-1795944600   sample-clickhouse-full   full-backup   2026-11-29T09:30:01Z   Delete            Succeeded   59s
```

The manifest backups are stored as separate `Snapshots` in the `sample-clickhouse-manifest` repository,

```bash
$ kubectl get snapshots -n demo -l=kubestash.com/repo-name=sample-clickhouse-manifest
NAME                                                              REPOSITORY                   SESSION           SNAPSHOT-TIME          DELETION-POLICY   PHASE       AGE
sample-clickhouse-manifest-sampliver-manifest-backup-1795944415   sample-clickhouse-manifest   manifest-backup   2026-11-29T09:27:15Z   Delete            Succeeded   3m45s
sample-clickhouse-manifest-sampliver-manifest-backup-1795944600   sample-clickhouse-manifest   manifest-backup   2026-11-29T09:30:00Z   Delete            Succeeded   60s
```

**Verify Incremental Backup:**

Let's check the pods which are related to the backup,

```bash
$ kubectl get pods -n demo
NAME                                                              READY   STATUS      RESTARTS   AGE
retention-policy-sample-clickhouse-archiver-full-bac-1795944j9p   0/1     Completed   0          7m15s
retention-policy-sample-clickhouse-archiver-full-bac-17959zhpwz   0/1     Completed   0          9m49s
retention-policy-sample-clickhouse-archiver-manifest-179598t2rn   0/1     Completed   0          7m46s
retention-policy-sample-clickhouse-archiver-manifest-17959qpxws   0/1     Completed   0          10m
sample-clickhouse-appscode-cluster-shard-0-0                      1/1     Running     0          12m
sample-clickhouse-appscode-cluster-shard-0-1                      1/1     Running     0          12m
sample-clickhouse-appscode-cluster-shard-1-0                      1/1     Running     0          12m
sample-clickhouse-appscode-cluster-shard-1-1                      1/1     Running     0          12m
sample-clickhouse-archiver-full-backup-1795944415-lq85d           0/1     Completed   0          10m
sample-clickhouse-archiver-full-backup-1795944600-szbfp           0/1     Completed   0          8m10s
sample-clickhouse-archiver-manifest-backup-1795944415-v2c9p       0/1     Completed   0          10m
sample-clickhouse-archiver-manifest-backup-1795944600-mm47q       0/1     Completed   0          8m10s
sample-clickhouse-keeper-0                                        1/1     Running     0          12m
sample-clickhouse-keeper-1                                        1/1     Running     0          12m
sample-clickhouse-keeper-2                                        1/1     Running     0          12m
sample-clickhouse-sidekick                                        1/1     Running     0          9m18s
trigger-sample-clickhouse-archiver-full-backup-29932410-4x9r7     0/1     Completed   0          8m11s
trigger-sample-clickhouse-archiver-manifest-backup-29932414th8l   0/1     Completed   0          8m11s
```

Here,
- Pods `sample-clickhouse-archiver-full-backup-*` performed the full backups. Each full backup also stores a copy of the manifests in its snapshot.
- Pods `sample-clickhouse-archiver-manifest-backup-*` performed the manifest backups into the `sample-clickhouse-manifest` repository.
- Pod `sample-clickhouse-sidekick` performs continuous incremental archiving. It stays in `Running` phase and runs an incremental backup cycle roughly every minute, archiving the changes made since the latest full backup.

Each incremental cycle backs up the metadata and data. You can follow the cycles in the `sidekick` logs,

```bash
$ kubectl logs -n demo sample-clickhouse-sidekick --tail=15
I1129 09:31:55.482744       1 helpers.go:347] Latest successful snapshot:  sample-clickhouse-full-sample-clarchiver-full-backup-1795944600
I1129 09:31:55.538224       1 output.go:290] Backup started with OperationID=2172875e-4a09-47ac-a3aa-5ca6a9dd7ef6 InitialStatus=CREATING_BACKUP
I1129 09:32:05.588120       1 output.go:337] Backup dc5v22pt3d5c73fq6qng-metadata completed successfully!
I1129 09:32:05.588148       1 archiver.go:225] Metadata incremental backup completed successfully
I1129 09:32:05.636514       1 output.go:58] Backup started with OperationID=5feec29b-3dc2-4d10-bbe5-4b106342db0e InitialStatus=CREATING_BACKUP
I1129 09:32:05.641059       1 output.go:58] Backup started with OperationID=8bac13e1-8227-4549-b19a-38d3eb8d5c8f InitialStatus=CREATING_BACKUP
I1129 09:32:15.685711       1 output.go:126] Backup dc5v22pt3d5c73fq6qng-shard-1 still in progress...
I1129 09:32:15.689648       1 output.go:105] Backup dc5v22pt3d5c73fq6qng-shard-0 completed successfully!
I1129 09:32:15.689663       1 archiver.go:274] Data incremental backup completed for shard 0
I1129 09:32:25.687365       1 output.go:105] Backup dc5v22pt3d5c73fq6qng-shard-1 completed successfully!
I1129 09:32:25.687391       1 archiver.go:274] Data incremental backup completed for shard 1
I1129 09:32:25.687404       1 archiver.go:187] Cluster incremental backup completed successfully for all 2 shards
I1129 09:32:26.618121       1 helpers.go:715] Wrote success marker at demo/sample-clickhouse/full-backup/repository/v1/full-backup/dump/incremental/1795944600/dc5v22pt3d5c73fq6qng/_SUCCESS
I1129 09:32:26.622310       1 helpers.go:677] Updated incremental path: base=sample-clickhouse-full-sample-clarchiver-full-backup-1795944600, path=kubestash/clickhouse-pitr/demo/sample-clickhouse/full-backup/repository/v1/full-backup/dump/incremental/1795944600/dc5v22pt3d5c73fq6qng
I1129 09:32:26.629203       1 incremental_backup.go:146] Incremental backup cycle completed in 31.149157319s
```

### Insert Incremental Data

Now, let's insert more data into the database over time. Each batch is picked up by the next incremental backup cycle of the `sidekick`.

Insert the second batch,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (5, 'Eve_shard0', 0), (6, 'Frank_shard0', 0);

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (7, 'Grace_shard1', 1), (8, 'Henry_shard1', 1);

:) exit
```

Insert the third batch,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (9, 'Ivy_shard0', 0), (10, 'Jack_shard0', 0), (11, 'Kate_shard0', 0);

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (12, 'Leo_shard1', 1), (13, 'Mia_shard1', 1);

:) exit
```

At this point, shard `0` holds ids `1, 2, 5, 6, 9, 10, 11` and shard `1` holds ids `3, 4, 7, 8, 12, 13` (13 rows in total). **This is the state we are going to restore to later.** Wait for the next incremental backup cycle to complete (check the `sidekick` logs as shown above); any time after that cycle and before the next batch is inserted is a valid recovery point for this state. In this run, the third batch was inserted at `09:31:34Z` and was archived by the incremental cycle that started at `09:31:55Z` and completed at `09:32:26Z` (the log shown above).

Some time later (the fourth batch was inserted at `09:33:40Z`), we insert two more batches into the *same, still-running* database — these rows must **not** appear in our restore.

Insert the fourth batch,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (14, 'Noah_shard0', 0), (15, 'Olivia_shard0', 0);

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (16, 'Paul_shard1', 1), (17, 'Quinn_shard1', 1), (18, 'Riley_shard1', 1);

:) exit
```

Insert the fifth batch,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (19, 'Sophia_shard0', 0), (20, 'Thomas_shard0', 0), (21, 'Uma_shard0', 0);

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) INSERT INTO demo_db.users VALUES (22, 'Victor_shard1', 1), (23, 'Willow_shard1', 1);

:) exit
```

The original database now has all 23 rows,

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

    ┌─id─┬─name──────────┬─shard_id─┐
 1. │  1 │ Alice_shard0  │        0 │
 2. │  2 │ Bob_shard0    │        0 │
 3. │  5 │ Eve_shard0    │        0 │
 4. │  6 │ Frank_shard0  │        0 │
 5. │  9 │ Ivy_shard0    │        0 │
 6. │ 10 │ Jack_shard0   │        0 │
 7. │ 11 │ Kate_shard0   │        0 │
 8. │ 14 │ Noah_shard0   │        0 │
 9. │ 15 │ Olivia_shard0 │        0 │
10. │ 19 │ Sophia_shard0 │        0 │
11. │ 20 │ Thomas_shard0 │        0 │
12. │ 21 │ Uma_shard0    │        0 │
    └────┴───────────────┴──────────┘

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

    ┌─id─┬─name───────────┬─shard_id─┐
 1. │  3 │ Charlie_shard1 │        1 │
 2. │  4 │ David_shard1   │        1 │
 3. │  7 │ Grace_shard1   │        1 │
 4. │  8 │ Henry_shard1   │        1 │
 5. │ 12 │ Leo_shard1     │        1 │
 6. │ 13 │ Mia_shard1     │        1 │
 7. │ 16 │ Paul_shard1    │        1 │
 8. │ 17 │ Quinn_shard1   │        1 │
 9. │ 18 │ Riley_shard1   │        1 │
10. │ 22 │ Victor_shard1  │        1 │
11. │ 23 │ Willow_shard1  │        1 │
    └────┴────────────────┴──────────┘

:) exit
```

```bash
$ kubectl exec -it -n demo sample-clickhouse-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT count() FROM demo_db.users_dist;

   ┌─count()─┐
1. │      23 │
   └─────────┘

:) exit
```

Note that we are **not** touching or dropping anything in the original `sample-clickhouse` database — it keeps running with all 23 rows. This lets us prove, side-by-side, that the restored database ends up with the *older* 13-row state (still correctly split across shards) instead of the latest data.

## Point-in-time Recovery

Point-In-Time Recovery allows you to restore a `ClickHouse` database to a specific point in time using the continuously archived incremental backups. This is particularly useful in scenarios where you need to recover to a state just before a specific error or unwanted change occurred — without necessarily touching the original database.

We use the recovery timestamp `2026-11-29T09:32:40Z`, which falls **after** the third batch was archived (incremental cycle completed at `09:32:26Z`) and **before** the fourth batch was inserted (`09:33:40Z`).

**Create Restored ClickHouse CR:**

```yaml
apiVersion: kubedb.com/v1alpha2
kind: ClickHouse
metadata:
  name: restored-clickhouse-pitr
  namespace: demo
spec:
  init:
    archiver:
      encryptionSecret:
        name: encrypt-secret
        namespace: demo
      fullDBRepository:
        name: sample-clickhouse-full
        namespace: demo
      manifestRepository:
        name: sample-clickhouse-manifest
        namespace: demo
      manifestOptions:
        archiver: true
        archiverRef:
          name: restored-clickhouse-archiver
          namespace: demo
      recoveryTimestamp: "2026-11-29T09:32:40Z"
  version: 25.7.1
  clusterTopology:
    clickHouseKeeper:
      externallyManaged: false
      spec:
        replicas: 3
        storage:
          storageClassName: "local-path"
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 1Gi
    cluster:
      name: appscode-cluster
      shards: 2
      replicas: 2
      podTemplate:
        spec:
          containers:
            - name: clickhouse
              resources:
                limits:
                  memory: 4Gi
                requests:
                  cpu: 1
                  memory: 2Gi
          initContainers:
            - name: clickhouse-init
              resources:
                limits:
                  memory: 1Gi
                requests:
                  cpu: 500m
                  memory: 512Mi
      storage:
        storageClassName: "local-path"
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
  deletionPolicy: WipeOut
```

Here,
- `spec.init.archiver.fullDBRepository` refers to the `Repository` created by the `ClickHouseArchiver` (named `<ClickHouse-name>-full` by convention, i.e. `sample-clickhouse-full`).
- `spec.init.archiver.recoveryTimestamp` specifies the point in time to recover to. KubeDB will restore the latest full backup taken before this timestamp together with the latest incremental backup taken before it.
- `spec.init.archiver.manifestRepository` refers to the manifest `Repository` created by the `ClickHouseArchiver` (named `<ClickHouse-name>-manifest` by convention, i.e. `sample-clickhouse-manifest`). KubeDB restores the manifests from the latest manifest snapshot taken at or before `recoveryTimestamp`. If `manifestRepository` is not set, the manifests are restored from the full backup snapshot in `fullDBRepository` instead. `manifestOptions` never changes which repository is used.
- `spec.init.archiver.manifestOptions` selects which manifests to restore. The auth secret is always restored. `archiver: true` also restores the `ClickHouseArchiver`, and `archiverRef` names the restored copy; it is needed here because `sample-clickhouse-archiver` still exists. Set `initScript: true` to also restore the init script `ConfigMap`.
- `spec.init.archiver.encryptionSecret` refers to the same encryption secret used by the `ClickHouseArchiver`.

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/clickhouse/pitr/examples/restored-clickhouse-pitr.yaml
clickhouse.kubedb.com/restored-clickhouse-pitr created
```

Let's check the pods which are related to the restore,

```bash
$ kubectl get pods -n demo | grep restored-clickhouse-pitr
restored-clickhouse-pitr-appscode-cluster-shard-0-0               1/1     Running     0          3m
restored-clickhouse-pitr-appscode-cluster-shard-0-1               1/1     Running     0          2m55s
restored-clickhouse-pitr-appscode-cluster-shard-1-0               1/1     Running     0          2m58s
restored-clickhouse-pitr-appscode-cluster-shard-1-1               1/1     Running     0          2m52s
restored-clickhouse-pitr-inc-backup-restorer-x8vtj                0/1     Completed   0          116s
restored-clickhouse-pitr-keeper-0                                 1/1     Running     0          3m3s
restored-clickhouse-pitr-keeper-1                                 1/1     Running     0          2m58s
restored-clickhouse-pitr-keeper-2                                 1/1     Running     0          2m54s
restored-clickhouse-pitr-manifest-restorer-66hzf                  0/1     Completed   0          3m16s
```

Here,
- Pod `restored-clickhouse-pitr-manifest-restorer-*` restores the manifests (the auth secret and, because of `manifestOptions`, the archiver) from the `sample-clickhouse-manifest` repository.
- Pod `restored-clickhouse-pitr-inc-backup-restorer-*` restores the latest full backup taken before `recoveryTimestamp` together with the latest incremental backup taken before `recoveryTimestamp`.

> Note: Restore process works sequentially. Manifest Restore --> Full-backup + Incremental Restore.

Let's watch the underlying `RestoreSession` objects,

```bash
$ kubectl get restoresession -n demo
NAME                                           REPOSITORY                   PHASE       DURATION   AGE
restored-clickhouse-pitr-inc-backup-restorer   sample-clickhouse-full       Succeeded   1m55s      117s
restored-clickhouse-pitr-manifest-restorer     sample-clickhouse-manifest   Succeeded   7s         3m16s
```

The manifest restorer read from `sample-clickhouse-manifest`. It used the manifest snapshot `sample-clickhouse-manifest-sampliver-manifest-backup-1795944600` (taken at `09:30:00Z`), the latest one before our recovery timestamp `09:32:40Z`,

```bash
$ kubectl get restoresession -n demo restored-clickhouse-pitr-manifest-restorer -o jsonpath='{.spec.dataSource.snapshot}'
sample-clickhouse-manifest-sampliver-manifest-backup-1795944600⏎
```

You can also see which backups were picked in the logs of the incremental restorer pod,

```bash
$ kubectl logs -n demo restored-clickhouse-pitr-inc-backup-restorer-x8vtj | grep -E "Starting restore|Selected Backup|completed successfully"
I1129 09:36:14.395721       1 pitr_restorer.go:115] Starting restore for snapshot: sample-clickhouse-full-sample-clarchiver-full-backup-1795944600
I1129 09:36:21.549518       1 helpers.go:495] Selected Backup For Restore: dc5v22pt3d5c73fq6qng
I1129 09:37:11.692486       1 output.go:454] Restore dc5v22pt3d5c73fq6qng-metadata completed successfully!
I1129 09:37:11.692497       1 wrapper.go:314] Metadata restore completed successfully
I1129 09:37:11.692538       1 wrapper.go:466] Starting restore for shard 1
I1129 09:37:11.692578       1 wrapper.go:466] Starting restore for shard 0
I1129 09:37:31.797657       1 output.go:222] Restore dc5v22pt3d5c73fq6qng-shard-1 completed successfully!
I1129 09:37:31.802566       1 output.go:222] Restore dc5v22pt3d5c73fq6qng-shard-0 completed successfully!
I1129 09:37:31.802586       1 wrapper.go:443] Cluster restore completed successfully for all 2 shards
I1129 09:37:31.802592       1 pitr_restorer.go:130] Restore completed successfully for snapshot: sample-clickhouse-full-sample-clarchiver-full-backup-1795944600
```

Here, the full backup `sample-clickhouse-full-sample-clarchiver-full-backup-1795944600` (taken at `09:30:01Z`) was restored together with the incremental backup `dc5v22pt3d5c73fq6qng`. That is the incremental backup cycle started at `09:31:55Z`, the last one before our recovery timestamp `09:32:40Z`.

#### Verify Restored Data:

At first, check if the database has gone into `Ready` state by the following command,

```bash
$ kubectl get clickhouse -n demo restored-clickhouse-pitr
NAME                       VERSION   STATUS   AGE
restored-clickhouse-pitr   25.7.1    Ready    3m16s
```

Now, let's exec into the pods to verify the restored data. The **original** `sample-clickhouse` database (which we never touched) still has all 23 rows, while the **restored** `restored-clickhouse-pitr` database — restored to `2026-11-29T09:32:40Z` — should only have the 13 rows that existed at that point in time, on the same shards as before.

Since the manifest restorer also restores the auth secret of the original database, the restored database uses the same credentials as `sample-clickhouse`,

```bash
$ kubectl get secret -n demo restored-clickhouse-pitr-auth -o jsonpath='{.data.username}' | base64 -d
admin⏎

$ kubectl get secret -n demo restored-clickhouse-pitr-auth -o jsonpath='{.data.password}' | base64 -d
psL)PHO!)ryZEcoX⏎
```

Since `spec.init.archiver.manifestOptions.archiver` is `true`, the manifest restorer also restored the `ClickHouseArchiver` under the name given in `archiverRef`. It is a copy of `sample-clickhouse-archiver` with the same backup storage, schedules and database selector. The restored database is not archived by it unless you reference it from the database's `spec.archiver.ref`.

```bash
$ kubectl get clickhousearchiver -n demo restored-clickhouse-archiver
NAME                           AGE
restored-clickhouse-archiver   4m22s
```

Let's check the data on every replica of each shard,

```bash
$ kubectl exec -it -n demo restored-clickhouse-pitr-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name─────────┬─shard_id─┐
1. │  1 │ Alice_shard0 │        0 │
2. │  2 │ Bob_shard0   │        0 │
3. │  5 │ Eve_shard0   │        0 │
4. │  6 │ Frank_shard0 │        0 │
5. │  9 │ Ivy_shard0   │        0 │
6. │ 10 │ Jack_shard0  │        0 │
7. │ 11 │ Kate_shard0  │        0 │
   └────┴──────────────┴──────────┘

:) exit
```

```bash
$ kubectl exec -it -n demo restored-clickhouse-pitr-appscode-cluster-shard-0-1 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name─────────┬─shard_id─┐
1. │  1 │ Alice_shard0 │        0 │
2. │  2 │ Bob_shard0   │        0 │
3. │  5 │ Eve_shard0   │        0 │
4. │  6 │ Frank_shard0 │        0 │
5. │  9 │ Ivy_shard0   │        0 │
6. │ 10 │ Jack_shard0  │        0 │
7. │ 11 │ Kate_shard0  │        0 │
   └────┴──────────────┴──────────┘

:) exit
```

```bash
$ kubectl exec -it -n demo restored-clickhouse-pitr-appscode-cluster-shard-1-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name───────────┬─shard_id─┐
1. │  3 │ Charlie_shard1 │        1 │
2. │  4 │ David_shard1   │        1 │
3. │  7 │ Grace_shard1   │        1 │
4. │  8 │ Henry_shard1   │        1 │
5. │ 12 │ Leo_shard1     │        1 │
6. │ 13 │ Mia_shard1     │        1 │
   └────┴────────────────┴──────────┘

:) exit
```

```bash
$ kubectl exec -it -n demo restored-clickhouse-pitr-appscode-cluster-shard-1-1 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT * FROM demo_db.users ORDER BY id;

   ┌─id─┬─name───────────┬─shard_id─┐
1. │  3 │ Charlie_shard1 │        1 │
2. │  4 │ David_shard1   │        1 │
3. │  7 │ Grace_shard1   │        1 │
4. │  8 │ Henry_shard1   │        1 │
5. │ 12 │ Leo_shard1     │        1 │
6. │ 13 │ Mia_shard1     │        1 │
   └────┴────────────────┴──────────┘

:) exit
```

And through the `Distributed` table,

```bash
$ kubectl exec -it -n demo restored-clickhouse-pitr-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SELECT count() FROM demo_db.users_dist;

   ┌─count()─┐
1. │      13 │
   └─────────┘

:) exit
```

Let's also verify that both table definitions were restored,

```bash
$ kubectl exec -it -n demo restored-clickhouse-pitr-appscode-cluster-shard-0-0 -- clickhouse-client --user admin --password 'psL)PHO!)ryZEcoX'

:) SHOW CREATE TABLE demo_db.users;

CREATE TABLE demo_db.users
(
    `id` UInt64,
    `name` String,
    `shard_id` UInt8
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/demo_db/users', '{replica}')
ORDER BY id
SETTINGS index_granularity = 8192

:) SHOW CREATE TABLE demo_db.users_dist;

CREATE TABLE demo_db.users_dist
(
    `id` UInt64,
    `name` String,
    `shard_id` UInt8
)
ENGINE = Distributed('{cluster}', 'demo_db', 'users', rand())

:) exit
```

As shown above, `restored-clickhouse-pitr` has exactly the 13 rows that existed at `2026-11-29T09:32:40Z` — ids `1, 2, 5, 6, 9, 10, 11` on both replicas of shard `0` and ids `3, 4, 7, 8, 12, 13` on both replicas of shard `1`. The rows of the fourth and fifth batches (ids `14`-`23`), which were inserted after the recovery timestamp, are correctly **not** present, while the original `sample-clickhouse` database still has all 23 rows. This confirms that `spec.init.archiver.recoveryTimestamp` recovers both the schema (`ReplicatedMergeTree` + `Distributed` tables) and the exact per-shard data to the specified historical point, rather than the latest available state.

### Cleaning up

To cleanup the Kubernetes resources created by this tutorial, run:

```bash
kubectl delete clickhouse -n demo restored-clickhouse-pitr
kubectl delete clickhouse -n demo sample-clickhouse
kubectl delete clickhousearchiver -n demo restored-clickhouse-archiver sample-clickhouse-archiver
kubectl delete retentionpolicies.storage.kubestash.com -n demo demo-retention
kubectl delete backupstorage -n demo s3-storage
kubectl delete secret -n demo s3-secret encrypt-secret
```
