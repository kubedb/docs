---
title: Backup & Restore Milvus | KubeStash
description: Backup and restore Milvus database using KubeStash
menu:
  docs_{{ .version }}:
    identifier: milvus-backup-logical-guide
    name: Guide
    parent: milvus-backup-logical
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Backup and Restore Milvus database using KubeStash

KubeStash allows you to back up and restore `Milvus` databases. A logical backup exports collections through the Milvus API with the [milvus-backup](https://github.com/zilliztech/milvus-backup) tool, so it works for `Standalone` and `Distributed` Milvus, with a KubeDB-managed or an externally managed meta etcd.

This guide shows how to back up a `Milvus` database to an S3 compatible bucket and restore it into another `Milvus` database. It also shows how to restore selected collections into the source database.

## Before You Begin

- At first, you need to have a Kubernetes cluster, and the `kubectl` command-line tool must be configured to communicate with your cluster.
- Install `KubeDB` with the `Milvus` and `Etcd` feature gates enabled, following the steps [here](/docs/setup/README.md).
- Install `KubeStash` in your cluster following the steps [here](https://kubestash.com/docs/latest/setup/install/kubestash).
- Create the `demo` namespace and deploy MinIO by following [Create the Demo Namespace](/docs/guides/milvus/quickstart/prerequisites.md#create-the-demo-namespace) and [Install MinIO](/docs/guides/milvus/quickstart/prerequisites.md#install-minio) up to step 2. This guide creates its own storage secrets.
- Install `curl` and `jq` on your workstation.

You should be familiar with the following `KubeStash` concepts:

- [BackupStorage](https://kubestash.com/docs/latest/concepts/crds/backupstorage/)
- [BackupConfiguration](https://kubestash.com/docs/latest/concepts/crds/backupconfiguration/)
- [BackupSession](https://kubestash.com/docs/latest/concepts/crds/backupsession/)
- [RestoreSession](https://kubestash.com/docs/latest/concepts/crds/restoresession/)
- [Addon](https://kubestash.com/docs/latest/concepts/crds/addon/)
- [Function](https://kubestash.com/docs/latest/concepts/crds/function/)
- [Task](https://kubestash.com/docs/latest/concepts/crds/addon/#task-specification)

Verify that the Milvus addon is installed:

```bash
$ kubectl get addons.addons.kubestash.com milvus-addon
NAME           AGE
milvus-addon   90s
```

> **Note:** YAML files used in this tutorial are stored in [docs/guides/milvus/backup/logical/examples](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples) directory of [kubedb/docs](https://github.com/kubedb/docs) repository.

## Backup Milvus

In this section, we are going to deploy a `Milvus` database, insert some data, and back it up into a MinIO bucket. The example uses a `Standalone` Milvus. The backup and restore steps are the same for `Distributed` mode.

### Deploy Sample Milvus Database

**Create Object Storage Secret:**

Milvus keeps its data in object storage. Below is the `Secret` for the sample database. Each Milvus needs its own `rootPath`.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: sample-milvus-storage-config
  namespace: demo
type: Opaque
stringData:
  address: "milvus-minio-hl.demo.svc.cluster.local"
  port: "9000"
  accessKeyID: "minio"
  secretAccessKey: "minio123"
  bucketName: "mlv-release"
  rootPath: "sample-milvus"
```

**Create Milvus CR:**

Below is the YAML of the sample `Milvus` CR:

```yaml
apiVersion: kubedb.com/v1alpha2
kind: Milvus
metadata:
  name: sample-milvus
  namespace: demo
spec:
  version: "2.6.11"
  topology:
    mode: Standalone
  objectStorage:
    configSecret:
      name: sample-milvus-storage-config
  storageType: Durable
  storage:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 1Gi
  deletionPolicy: WipeOut
```

`.spec.metaStorage` is omitted, so KubeDB creates and manages the meta etcd itself, as an `Etcd` object named `sample-milvus-etcd`. You do not need an external etcd or a separate etcd operator.

Create the above resources,

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/sample-milvus-storage-config.yaml
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/sample-milvus.yaml
secret/sample-milvus-storage-config created
milvus.kubedb.com/sample-milvus created
```

Let's check if the database is ready to use. It takes a few minutes,

```bash
$ kubectl get milvuses.kubedb.com -n demo sample-milvus
NAME            VERSION   STATUS   AGE
sample-milvus   2.6.11    Ready    4m15s
```

KubeDB creates an auth `Secret`, a `Service` and an `AppBinding` for the database,

```bash
$ kubectl get secret -n demo sample-milvus-auth
NAME                 TYPE                       DATA   AGE
sample-milvus-auth   kubernetes.io/basic-auth   2      3m19s

$ kubectl get service -n demo sample-milvus
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                       AGE
sample-milvus   ClusterIP   10.43.184.233   <none>        19530/TCP,9091/TCP,8080/TCP   3m19s

$ kubectl get appbindings -n demo sample-milvus
NAME            TYPE                VERSION   AGE
sample-milvus   kubedb.com/milvus   2.6.11    3m2s
```

KubeStash uses the `AppBinding` to find the service and the credentials of the target database. It looks like this,

```yaml
apiVersion: appcatalog.appscode.com/v1alpha1
kind: AppBinding
metadata:
  name: sample-milvus
  namespace: demo
spec:
  appRef:
    apiGroup: kubedb.com
    kind: Milvus
    name: sample-milvus
    namespace: demo
  clientConfig:
    service:
      name: sample-milvus
      path: /
      port: 19530
      scheme: http
  secret:
    apiGroup: ""
    kind: Secret
    name: sample-milvus-auth
  type: kubedb.com/milvus
  version: 2.6.11
```

**Insert Sample Data:**

Forward the REST port of the database in a separate terminal,

```bash
$ kubectl port-forward -n demo svc/sample-milvus 8080:8080
```

Read the `root` password and create two collections, `products` and `reviews`,

```bash
$ PASSWORD=$(kubectl get secret -n demo sample-milvus-auth -o jsonpath='{.data.password}' | base64 -d)

$ for c in products reviews; do
    curl -s -X POST "http://localhost:8080/v2/vectordb/collections/create" \
      -H "Authorization: Bearer root:${PASSWORD}" \
      -H "Content-Type: application/json" \
      -d '{"collectionName": "'$c'", "dbName": "default", "dimension": 4, "metricType": "L2"}' | jq -c .
  done
{"code":0,"data":{}}
{"code":0,"data":{}}
```

Insert a few entities into each of them,

```bash
$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/insert" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{
      "collectionName": "products",
      "dbName": "default",
      "data": [
        {"id": 1, "vector": [0.1, 0.2, 0.3, 0.4], "name": "laptop"},
        {"id": 2, "vector": [0.5, 0.6, 0.7, 0.8], "name": "phone"},
        {"id": 3, "vector": [0.9, 0.8, 0.7, 0.6], "name": "camera"}
      ]
    }' | jq -c .
{"code":0,"cost":0,"data":{"insertCount":3,"insertIds":[1,2,3]}}

$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/insert" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{
      "collectionName": "reviews",
      "dbName": "default",
      "data": [
        {"id": 1, "vector": [0.4, 0.3, 0.2, 0.1], "text": "great"},
        {"id": 2, "vector": [0.8, 0.7, 0.6, 0.5], "text": "good"}
      ]
    }' | jq -c .
{"code":0,"cost":0,"data":{"insertCount":2,"insertIds":[1,2]}}
```

Verify the data,

```bash
$ curl -s -X POST "http://localhost:8080/v2/vectordb/collections/list" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"dbName": "default"}' | jq -c .data
["health_check_test","products","reviews"]

$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/query" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default", "filter": "id >= 0", "outputFields": ["*"], "consistencyLevel": "Strong"}' | jq -c '.data[]'
{"id":1,"name":"laptop","vector":[0.1,0.2,0.3,0.4]}
{"id":2,"name":"phone","vector":[0.5,0.6,0.7,0.8]}
{"id":3,"name":"camera","vector":[0.9,0.8,0.7,0.6]}
```

`health_check_test` belongs to the KubeDB health checker. A restore always skips it.

### Prepare Backend

We are going to store the backup in a separate bucket of the same MinIO. For production, use a storage that does not share a failure domain with the database. The Milvus addon supports S3 compatible storage only (`provider: s3`).

**Create Bucket:**

```bash
$ kubectl exec -n demo milvus-minio-default-0 -c minio -- sh -c \
    'export MC_CONFIG_DIR=/tmp/.mc; mc alias set local http://localhost:9000 minio minio123 && mc mb local/milvus-backup'
Added `local` successfully.
Bucket created successfully `local/milvus-backup`.
```

**Create Secret:**

```bash
$ kubectl create secret generic -n demo s3-secret \
    --from-literal=AWS_ACCESS_KEY_ID=minio \
    --from-literal=AWS_SECRET_ACCESS_KEY=minio123
secret/s3-secret created
```

**Create BackupStorage:**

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
      endpoint: http://milvus-minio-hl.demo.svc.cluster.local:9000
      bucket: milvus-backup
      region: us-east-1
      prefix: demo
      secretName: s3-secret
  usagePolicy:
    allowedNamespaces:
      from: All
  default: true
  deletionPolicy: Delete
```

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/backupstorage.yaml
backupstorage.storage.kubestash.com/s3-storage created
```

Check that the storage is `Ready`,

```bash
$ kubectl get backupstorage -n demo s3-storage
NAME         PROVIDER   DEFAULT   DELETION-POLICY   TOTAL-SIZE   PHASE   AGE
s3-storage   s3         true      Delete                         Ready   2s
```

**Create RetentionPolicy:**

The `RetentionPolicy` specifies how the old `Snapshot`s are cleaned up.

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
  maxRetentionPeriod: 2mo
  successfulSnapshots:
    last: 5
  usagePolicy:
    allowedNamespaces:
      from: All
```

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/retentionpolicy.yaml
retentionpolicy.storage.kubestash.com/demo-retention created
```

### Backup

**Create BackupConfiguration:**

Below is the YAML of the `BackupConfiguration` that backs up `sample-milvus`:

```yaml
apiVersion: core.kubestash.com/v1alpha1
kind: BackupConfiguration
metadata:
  name: sample-milvus-backup
  namespace: demo
spec:
  target:
    apiGroup: kubedb.com
    kind: Milvus
    namespace: demo
    name: sample-milvus
  backends:
    - name: s3-backend
      storageRef:
        namespace: demo
        name: s3-storage
      retentionPolicy:
        name: demo-retention
        namespace: demo
  sessions:
    - name: frequent-backup
      scheduler:
        schedule: "*/5 * * * *"
        jobTemplate:
          backoffLimit: 1
      repositories:
        - name: s3-milvus-repo
          backend: s3-backend
          directory: /milvus
      addon:
        name: milvus-addon
        tasks:
          - name: logical-backup
```

Here,

- `.spec.target` refers to the `sample-milvus` database.
- `.spec.sessions[*].scheduler.schedule` takes a backup every 5 minutes. Use a longer interval in production.
- `.spec.sessions[*].addon.tasks[*].name` selects the `logical-backup` task of `milvus-addon`. Without `params`, it backs up every collection.

`milvus-backup` does not encrypt the backup, so the repository has no `encryptionSecret`. Restrict access to the bucket, and use server-side encryption if you need encryption at rest.

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/backupconfiguration.yaml
backupconfiguration.core.kubestash.com/sample-milvus-backup created
```

**Verify Backup Setup:**

If everything goes well, the phase of the `BackupConfiguration` is `Ready`, and KubeStash creates a `Repository` and a `CronJob`,

```bash
$ kubectl get backupconfiguration -n demo sample-milvus-backup
NAME                   PHASE   PAUSED   AGE
sample-milvus-backup   Ready            11s

$ kubectl get repositories.storage.kubestash.com -n demo s3-milvus-repo
NAME             INTEGRITY   SNAPSHOT-COUNT   SIZE   PHASE   LAST-SUCCESSFUL-BACKUP   AGE
s3-milvus-repo               0                0 B    Ready                            10s

$ kubectl get cronjob -n demo
NAME                                           SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
trigger-sample-milvus-backup-frequent-backup   */5 * * * *   <none>     False     0        <none>          0s
```

**Verify BackupSession:**

KubeStash triggers a backup as soon as the `BackupConfiguration` is ready. After that, it follows the schedule.

```bash
$ kubectl get backupsession -n demo
NAME                                              INVOKER-TYPE          INVOKER-NAME           PHASE       DURATION   AGE
sample-milvus-backup-frequent-backup-1797942250   BackupConfiguration   sample-milvus-backup   Succeeded   21s        21s
```

**Verify Backup:**

Once the backup is complete, the `Repository` shows the new `Snapshot`,

```bash
$ kubectl get repositories.storage.kubestash.com -n demo s3-milvus-repo
NAME             INTEGRITY   SNAPSHOT-COUNT   SIZE        PHASE   LAST-SUCCESSFUL-BACKUP   AGE
s3-milvus-repo               1                5.885 KiB   Ready   21s                      31s

$ kubectl get snapshots.storage.kubestash.com -n demo -l=kubestash.com/repo-name=s3-milvus-repo
NAME                                                             REPOSITORY       SESSION           SNAPSHOT-TIME          DELETION-POLICY   PHASE       AGE
s3-milvus-repo-sample-milvus-backup-frequent-backup-1797942250   s3-milvus-repo   frequent-backup   2026-12-22T12:24:21Z   Delete            Succeeded   21s
```

The `Snapshot` YAML shows the backed up component. Use the name of your own `Snapshot`,

```bash
$ kubectl get snapshots.storage.kubestash.com -n demo <snapshot-name> -o yaml
```

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: Snapshot
metadata:
  annotations:
    kubedb.com/db-version: 2.6.11
    milvus.kubedb.com/backup-dir: 01MAEVBDYEPYNYYDD5X1AKVENF
  labels:
    kubestash.com/app-ref-kind: Milvus
    kubestash.com/app-ref-name: sample-milvus
    kubestash.com/app-ref-namespace: demo
    kubestash.com/repo-name: s3-milvus-repo
  name: s3-milvus-repo-sample-milvus-backup-frequent-backup-1797942250
  namespace: demo
spec:
  appRef:
    apiGroup: kubedb.com
    kind: Milvus
    name: sample-milvus
    namespace: demo
  backupSession: sample-milvus-backup-frequent-backup-1797942250
  deletionPolicy: Delete
  repository: s3-milvus-repo
  session: frequent-backup
  snapshotID: 01MAEVBDYEPYNYYDD5X1AKVENF
  type: FullBackup
  version: v1
status:
  components:
    dump:
      duration: 3s
      path: repository/v1/frequent-backup/dump
      phase: Succeeded
      size: 5.885 KiB
  phase: Succeeded
  size: 5.885 KiB
  snapshotTime: "2026-12-22T12:24:21Z"
  totalComponents: 1
```

The restores below use the latest `Snapshot`. Pause the scheduled backups, so that a later backup does not replace it while you follow this guide,

```bash
$ kubectl patch backupconfiguration -n demo sample-milvus-backup --type merge -p '{"spec":{"paused":true}}'
backupconfiguration.core.kubestash.com/sample-milvus-backup patched
```

## Restore

In this section, we are going to restore the backup into a new `Milvus` database.

### Deploy Restore Target

Below are the object storage `Secret` and the `Milvus` CR of the new database. Its `rootPath` differs from the one of `sample-milvus`.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: restored-milvus-storage-config
  namespace: demo
type: Opaque
stringData:
  address: "milvus-minio-hl.demo.svc.cluster.local"
  port: "9000"
  accessKeyID: "minio"
  secretAccessKey: "minio123"
  bucketName: "mlv-release"
  rootPath: "restored-milvus"
```

```yaml
apiVersion: kubedb.com/v1alpha2
kind: Milvus
metadata:
  name: restored-milvus
  namespace: demo
spec:
  version: "2.6.11"
  topology:
    mode: Standalone
  objectStorage:
    configSecret:
      name: restored-milvus-storage-config
  storageType: Durable
  storage:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 1Gi
  deletionPolicy: WipeOut
```

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/restored-milvus-storage-config.yaml
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/restored-milvus.yaml
secret/restored-milvus-storage-config created
milvus.kubedb.com/restored-milvus created
```

Wait until the database is `Ready`,

```bash
$ kubectl get milvuses.kubedb.com -n demo restored-milvus
NAME              VERSION   STATUS   AGE
restored-milvus   2.6.11    Ready    3m10s
```

### Create RestoreSession

```yaml
apiVersion: core.kubestash.com/v1alpha1
kind: RestoreSession
metadata:
  name: sample-milvus-restore
  namespace: demo
spec:
  target:
    apiGroup: kubedb.com
    kind: Milvus
    namespace: demo
    name: restored-milvus
  dataSource:
    repository: s3-milvus-repo
    snapshot: latest
  addon:
    name: milvus-addon
    tasks:
      - name: logical-backup-restore
        params:
          inPlaceRestore: "true"
```

Here,

- `.spec.target` refers to the `restored-milvus` database.
- `.spec.dataSource` refers to the latest `Snapshot` of the `s3-milvus-repo` repository.
- `inPlaceRestore: "true"` restores the collections under their original names. Without it, every restored collection gets the suffix `_restored`.

> **Warning:** `inPlaceRestore: "true"` drops a collection of the target that has the same name as a restored one. This is safe here because `restored-milvus` is new and empty.

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/restoresession.yaml
restoresession.core.kubestash.com/sample-milvus-restore created
```

Wait until the `RestoreSession` has succeeded,

```bash
$ kubectl get restoresession -n demo sample-milvus-restore
NAME                    REPOSITORY       PHASE       DURATION   AGE
sample-milvus-restore   s3-milvus-repo   Succeeded   22s        22s
```

### Verify Restored Data

Stop the earlier port-forward and forward the REST port of the restored database in a separate terminal,

```bash
$ kubectl port-forward -n demo svc/restored-milvus 8080:8080
```

The restored database has its own `root` password. Read it and list the collections,

```bash
$ PASSWORD=$(kubectl get secret -n demo restored-milvus-auth -o jsonpath='{.data.password}' | base64 -d)

$ curl -s -X POST "http://localhost:8080/v2/vectordb/collections/list" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"dbName": "default"}' | jq -c .data
["health_check_test","products","reviews"]
```

A restore brings back the data and the indexes, but it does not load the collections into memory. Load them before you query them, otherwise Milvus returns `collection not loaded`,

```bash
$ for c in products reviews; do
    curl -s -X POST "http://localhost:8080/v2/vectordb/collections/load" \
      -H "Authorization: Bearer root:${PASSWORD}" \
      -H "Content-Type: application/json" \
      -d '{"collectionName": "'$c'", "dbName": "default"}' | jq -c .
  done
{"code":0,"data":{}}
{"code":0,"data":{}}

$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/query" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default", "filter": "id >= 0", "outputFields": ["*"], "consistencyLevel": "Strong"}' | jq -c '.data[]'
{"id":1,"name":"laptop","vector":[0.1,0.2,0.3,0.4]}
{"id":2,"name":"phone","vector":[0.5,0.6,0.7,0.8]}
{"id":3,"name":"camera","vector":[0.9,0.8,0.7,0.6]}

$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/query" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "reviews", "dbName": "default", "filter": "id >= 0", "outputFields": ["*"], "consistencyLevel": "Strong"}' | jq -c '.data[]'
{"id":1,"text":"great","vector":[0.4,0.3,0.2,0.1]}
{"id":2,"text":"good","vector":[0.8,0.7,0.6,0.5]}
```

Run a vector search to check that the index has been restored too,

```bash
$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/search" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default", "data": [[0.5, 0.6, 0.7, 0.8]], "limit": 1, "outputFields": ["name"]}' | jq -c .data
[{"distance":0,"id":2,"name":"phone"}]
```

The collections of `sample-milvus` are now available in `restored-milvus`.

## Restore Selected Collections into the Source Database

### Next to the Existing Collections

```yaml
apiVersion: core.kubestash.com/v1alpha1
kind: RestoreSession
metadata:
  name: sample-milvus-restore-suffix
  namespace: demo
spec:
  target:
    apiGroup: kubedb.com
    kind: Milvus
    namespace: demo
    name: sample-milvus
  dataSource:
    repository: s3-milvus-repo
    snapshot: latest
  addon:
    name: milvus-addon
    tasks:
      - name: logical-backup-restore
        params:
          collections: "default.products"
          restoreSuffix: "_restored"
```

This `RestoreSession` restores only the `products` collection into `sample-milvus` as `products_restored`. The original collection stays as it is.

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/restoresession-suffix.yaml
restoresession.core.kubestash.com/sample-milvus-restore-suffix created

$ kubectl get restoresession -n demo sample-milvus-restore-suffix
NAME                           REPOSITORY       PHASE       DURATION   AGE
sample-milvus-restore-suffix   s3-milvus-repo   Succeeded   19s        18s
```

Forward the REST port of the source database again and list its collections,

```bash
$ kubectl port-forward -n demo svc/sample-milvus 8080:8080
```

```bash
$ PASSWORD=$(kubectl get secret -n demo sample-milvus-auth -o jsonpath='{.data.password}' | base64 -d)

$ curl -s -X POST "http://localhost:8080/v2/vectordb/collections/list" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"dbName": "default"}' | jq -c .data
["health_check_test","products","reviews","products_restored"]
```

Load `products_restored`, as shown above, before you query it.

A second restore with the same suffix fails, because `products_restored` already exists. Drop that collection first, use another suffix, or set `dropExistCollection: "true"`.

### In Place

```yaml
apiVersion: core.kubestash.com/v1alpha1
kind: RestoreSession
metadata:
  name: sample-milvus-restore-in-place
  namespace: demo
spec:
  target:
    apiGroup: kubedb.com
    kind: Milvus
    namespace: demo
    name: sample-milvus
  dataSource:
    repository: s3-milvus-repo
    snapshot: latest
  addon:
    name: milvus-addon
    tasks:
      - name: logical-backup-restore
        params:
          collections: "default.products"
          inPlaceRestore: "true"
```

This `RestoreSession` replaces the `products` collection of `sample-milvus` with the one from the backup.

> **Warning:** An in-place restore drops the existing collection. Entities written after the backup are lost. Always set `collections`, so that only the collections you name are replaced.

To see the effect, delete an entity from `products` first,

```bash
$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/delete" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default", "filter": "id == 3"}' | jq -c .
{"code":0,"data":{"deleteCount":1}}

$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/query" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default", "filter": "id >= 0", "outputFields": ["*"], "consistencyLevel": "Strong"}' | jq -c '.data[]'
{"id":1,"name":"laptop","vector":[0.1,0.2,0.3,0.4]}
{"id":2,"name":"phone","vector":[0.5,0.6,0.7,0.8]}
```

Create the `RestoreSession` and wait until it has succeeded,

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/backup/logical/examples/restoresession-in-place.yaml
restoresession.core.kubestash.com/sample-milvus-restore-in-place created

$ kubectl get restoresession -n demo sample-milvus-restore-in-place
NAME                             REPOSITORY       PHASE       DURATION   AGE
sample-milvus-restore-in-place   s3-milvus-repo   Succeeded   17s        16s
```

Load the replaced collection again and query it. The deleted entity is back,

```bash
$ curl -s -X POST "http://localhost:8080/v2/vectordb/collections/load" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default"}' | jq -c .
{"code":0,"data":{}}

$ curl -s -X POST "http://localhost:8080/v2/vectordb/entities/query" \
    -H "Authorization: Bearer root:${PASSWORD}" \
    -H "Content-Type: application/json" \
    -d '{"collectionName": "products", "dbName": "default", "filter": "id >= 0", "outputFields": ["*"], "consistencyLevel": "Strong"}' | jq -c '.data[]'
{"id":1,"name":"laptop","vector":[0.1,0.2,0.3,0.4]}
{"id":2,"name":"phone","vector":[0.5,0.6,0.7,0.8]}
{"id":3,"name":"camera","vector":[0.9,0.8,0.7,0.6]}
```

## Task Parameters

Set these under `addon.tasks[*].params`. All values are strings.

| Task | Parameter | Default | Description |
|---|---|---|---|
| `logical-backup` | `collections` | `""` | Comma-separated `<db>.<collection>` list to back up. Empty backs up every collection. |
| `logical-backup` | `backupTimeout` | `0s` | Time limit of the backup, as a Go duration such as `6h`. `0s` means no limit. |
| `logical-backup-restore` | `collections` | `""` | Comma-separated `<db>.<collection>` list to restore. Empty restores every collection of the `Snapshot`. |
| `logical-backup-restore` | `restoreSuffix` | `_restored` | Suffix of the restored collection names. |
| `logical-backup-restore` | `inPlaceRestore` | `false` | Restore under the original names and replace the existing collections. Do not combine it with a custom `restoreSuffix`. |
| `logical-backup-restore` | `dropExistCollection` | `false` | Drop a collection of the target that has the name of a restored one, instead of failing. |
| `logical-backup-restore` | `restoreTimeout` | `0s` | Time limit of the restore, as a Go duration. |

## Limitations

- Restored collections are not loaded. Load them before you query them.
- Users and roles are part of the backup, but a restore does not bring them back. Create them again in the restored database.
- The smallest unit of a restore is a collection. A single partition cannot be restored.
- A logical backup has no point-in-time recovery. Use [Base Backup and Point-in-time Recovery](/docs/guides/milvus/backup/archiver.md) for that.

## Cleanup

To clean up the Kubernetes resources created by this tutorial, run:

```bash
kubectl delete backupconfigurations.core.kubestash.com -n demo sample-milvus-backup
kubectl delete restoresessions.core.kubestash.com -n demo sample-milvus-restore sample-milvus-restore-suffix sample-milvus-restore-in-place
kubectl delete backupstorage -n demo s3-storage
kubectl delete retentionpolicies.storage.kubestash.com -n demo demo-retention
kubectl delete milvuses.kubedb.com -n demo restored-milvus sample-milvus
kubectl delete secret -n demo s3-secret sample-milvus-storage-config restored-milvus-storage-config sample-milvus-etcd-auth restored-milvus-etcd-auth
```

This does not delete the objects in the `milvus-backup` bucket or the data of the two databases in the `mlv-release` bucket. See [Delete a Milvus Instance's Object-Storage Data](/docs/guides/milvus/quickstart/prerequisites.md#delete-a-milvus-instances-object-storage-data) to remove them, and the [quickstart cleanup](/docs/guides/milvus/quickstart/prerequisites.md#cleanup) to remove MinIO.
