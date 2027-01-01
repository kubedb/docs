---
title: DB2 Quickstart
menu:
  docs_{{ .version }}:
    identifier: guides-db2-quickstart-overview
    name: Overview
    parent: guides-db2-quickstart
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# DB2 QuickStart

This tutorial will show you how to use KubeDB to run a standalone [IBM Db2](https://www.ibm.com/products/db2) database.

## Before You Begin

- You need to have a Kubernetes cluster, and the `kubectl` command-line tool must be configured to communicate with your cluster. If you do not already have a cluster, you can create one by using [kind](https://kind.sigs.k8s.io/docs/user/quick-start/). The nodes must be `amd64`, and the cluster must allow privileged containers.

- Install the KubeDB operator in your cluster following the steps [here](/docs/setup/README.md). Include `--set global.featureGates.DB2=true` in the helm command to enable `DB2`.

- To keep things isolated, this tutorial uses a separate namespace called `demo`.

  ```bash
  $ kubectl create ns demo
  namespace/demo created
  ```

> Note: YAML files used in this tutorial are stored in [docs/examples/db2/quickstart](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/examples/db2/quickstart) folder in GitHub repository [kubedb/docs](https://github.com/kubedb/docs).

## Find Available StorageClass

KubeDB stores the data of the database in a PVC, so you need a [StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/). Check the ones in your cluster:

```bash
$ kubectl get storageclass
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  47d
```

This tutorial uses the default StorageClass. To use another one, set its name in `spec.storage.storageClassName`.

## Find Available DB2Version

When you install KubeDB, it creates a `DB2Version` for every supported Db2 version:

```bash
$ kubectl get db2versions
NAME       VERSION    DB_IMAGE                            DEPRECATED   AGE
11.5.8.0   11.5.8.0   docker.io/ibmcom/db2:11.5.8.0                    47d
```

To learn more, see the [DB2Version concept](/docs/guides/db2/concepts/catalog.md).

## Create a DB2 Database

Below is the `DB2` object created in this tutorial:

```yaml
apiVersion: kubedb.com/v1alpha2
kind: DB2
metadata:
  name: db2-quickstart
  namespace: demo
spec:
  version: "11.5.8.0"
  replicas: 1
  storageType: Durable
  storage:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 10Gi
  podTemplate:
    spec:
      containers:
        - name: db2
          resources:
            requests:
              cpu: 500m
              memory: 3Gi
  deletionPolicy: Delete
```

Here,

- `spec.version` is the name of the `DB2Version` where the docker images are specified.
- `spec.replicas` is the number of Db2 pods. `1` creates a standalone database. With `2` or more you get an [HADR cluster](/docs/guides/db2/clustering/hadr-cluster.md).
- `spec.storageType` is `Durable`, so the data is stored in a PVC.
- `spec.storage` specifies the PVC that is created for the pod.
- `spec.podTemplate.spec.containers` sets the resources of the `db2` container. This container must always be listed.
- `spec.deletionPolicy` controls what happens to the resources when the `DB2` object is deleted. `Delete` removes the PVC and keeps the Secret.

To learn about all the fields, see the [DB2 concept](/docs/guides/db2/concepts/db2.md).

Let's create the `DB2` object:

```bash
$ kubectl create -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/examples/db2/quickstart/db2-quickstart.yaml
db2.kubedb.com/db2-quickstart created
```

> KubeDB accepts the [Db2 license](https://www.ibm.com/support/customer/csol/terms/) for you, by setting `LICENSE=accept` in the `db2` container. Make sure that you agree with its terms.

Wait until the database is `Ready`. This takes about two minutes after the images are pulled, because Db2 creates the instance and the `TESTDB` database when it starts for the first time:

```bash
$ kubectl wait db2 -n demo db2-quickstart --for=jsonpath='{.status.phase}'=Ready --timeout=15m
db2.kubedb.com/db2-quickstart condition met
```

Right after that, KubeDB turns on archive logging, which backups and HADR need. For this it takes the database offline once for a short time. Wait until that is done before you use the database for the first time:

```bash
$ until kubectl exec -n demo db2-quickstart-0 -c db2 -- su - db2inst1 -c "db2 connect to TESTDB >/dev/null; db2 get db cfg for TESTDB show detail | grep LOGARCHMETH1" 2>/dev/null | grep "= DISK"; do sleep 5; done
 First log archive method                 (LOGARCHMETH1) = DISK:/database/logs/       DISK:/database/logs/
```

## Explore the Created Resources

KubeDB creates the following resources:

```bash
$ kubectl get db2,petset,pod,svc,secret,pvc -n demo
NAME                            TYPE                  VERSION    STATUS   AGE
db2.kubedb.com/db2-quickstart   kubedb.com/v1alpha2   11.5.8.0   Ready    93s

NAME                                          DESIRED   READY   AGE
petset.apps.k8s.appscode.com/db2-quickstart   1         1       93s

NAME                   READY   STATUS    RESTARTS   AGE
pod/db2-quickstart-0   2/2     Running   0          93s

NAME                          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)              AGE
service/db2-quickstart        ClusterIP   10.43.191.24   <none>        50000/TCP            93s
service/db2-quickstart-pods   ClusterIP   None           <none>        50000/TCP,8080/TCP   93s

NAME                         TYPE                       DATA   AGE
secret/db2-quickstart-auth   kubernetes.io/basic-auth   2      93s

NAME                                              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/db2-data-db2-quickstart-0   Bound    pvc-58eb4c33-9698-42c8-88c1-c0380da58d9b   10Gi       RWO            local-path     <unset>                 93s
```

- The `db2-quickstart` PetSet runs the pod. The pod has two containers: `db2` runs the database, and `db2-coordinator` checks its health.
- The `db2-quickstart` Service is the address for your applications. `db2-quickstart-pods` is the governing service of the pod.
- The `db2-quickstart-auth` Secret has the credentials.
- The `db2-data-db2-quickstart-0` PVC has the data.

The conditions of the `DB2` object show how far KubeDB is, and what is wrong if the database does not become `Ready`:

```bash
$ kubectl get db2 -n demo db2-quickstart -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
ProvisioningStarted=True DatabaseProvisioningStartedSuccessfully: The KubeDB operator has started provisioning DB2: demo/db2-quickstart
ReplicaReady=True AllReplicasReady: All replicas are ready
AcceptingConnection=True AcceptingConnection: The DB2/db2-quickstart is accepting connection
Ready=True AllReplicasReady: DB is ready because of server getting Online and Running state
Provisioned=True DatabaseSuccessfullyProvisioned: The DB2: demo/db2-quickstart is successfully provisioned and ready.
```

## Insert Data

Connect to `TESTDB` in the pod as the instance owner `db2inst1`, create a table and insert some rows:

```bash
$ kubectl exec -it -n demo db2-quickstart-0 -c db2 -- su - db2inst1
$ db2 connect to TESTDB
$ db2 "create table music (id int not null primary key, artist varchar(40))"
DB20000I  The SQL command completed successfully.
$ db2 "insert into music values (1,'Bon Jovi'),(2,'Queen')"
DB20000I  The SQL command completed successfully.
$ db2 "select * from music order by id"

ID          ARTIST
----------- ----------------------------------------
          1 Bon Jovi
          2 Queen

  2 record(s) selected.
$ exit
```

## Connect from an Application

Get the credentials from the `db2-quickstart-auth` Secret:

```bash
$ kubectl get secret -n demo db2-quickstart-auth -o jsonpath='{.data.username}' | base64 -d
db2inst1
$ kubectl get secret -n demo db2-quickstart-auth -o jsonpath='{.data.password}' | base64 -d
FUh_8WksD_AxlsZf
```

Inside the Kubernetes cluster, applications connect to the Service at `db2-quickstart.demo.svc:50000`. The following pod does that with the Python driver of Db2. It reads the credentials from the Secret:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db2-client
  namespace: demo
spec:
  restartPolicy: Never
  containers:
    - name: client
      image: python:3.12
      env:
        - name: DB2_USER
          valueFrom:
            secretKeyRef:
              name: db2-quickstart-auth
              key: username
        - name: DB2_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db2-quickstart-auth
              key: password
      command:
        - bash
        - -c
        - |
          pip install -q --disable-pip-version-check --root-user-action=ignore ibm_db
          python - <<EOF
          import os, ibm_db_dbi
          conn = ibm_db_dbi.connect(
              "DATABASE=TESTDB;HOSTNAME=db2-quickstart.demo.svc;PORT=50000;PROTOCOL=TCPIP;"
              f"UID={os.environ['DB2_USER']};PWD={os.environ['DB2_PASSWORD']}")
          cur = conn.cursor()
          cur.execute("select id, artist from music order by id")
          for row in cur.fetchall():
              print(row)
          EOF
```

```bash
$ kubectl create -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/examples/db2/quickstart/db2-client.yaml
pod/db2-client created

$ kubectl wait pod -n demo db2-client --for=jsonpath='{.status.phase}'=Succeeded --timeout=5m
pod/db2-client condition met

$ kubectl logs -n demo db2-client
(1, 'Bon Jovi')
(2, 'Queen')
```

## Restart the Database

The data is in the PVC, so it survives the loss of the pod. Delete the pod, and KubeDB creates it again:

```bash
$ kubectl delete pod -n demo db2-quickstart-0
pod "db2-quickstart-0" deleted from demo namespace

$ kubectl wait pod -n demo db2-quickstart-0 --for=create --timeout=2m
pod/db2-quickstart-0 condition met

$ kubectl wait pod -n demo db2-quickstart-0 --for=condition=Ready --timeout=5m
pod/db2-quickstart-0 condition met
```

Db2 needs up to a minute longer to start inside the pod. Try to connect until it answers, then read the table:

```bash
$ until kubectl exec -n demo db2-quickstart-0 -c db2 -- su - db2inst1 -c "db2 connect to TESTDB" >/dev/null 2>&1; do sleep 5; done

$ kubectl exec -n demo db2-quickstart-0 -c db2 -- su - db2inst1 -c "db2 connect to TESTDB >/dev/null; db2 'select * from music order by id'"

ID          ARTIST
----------- ----------------------------------------
          1 Bon Jovi
          2 Queen

  2 record(s) selected.
```

A standalone database is not available while its pod restarts. If you need a database that keeps running, use an [HADR cluster](/docs/guides/db2/clustering/hadr-cluster.md).

## Cleaning Up

`spec.deletionPolicy` decides what is left after you delete the `DB2` object:

| `deletionPolicy`   | PVC     | Secret  |
|--------------------|:-------:|:-------:|
| `Halt`             | kept    | kept    |
| `Delete` (default) | deleted | kept    |
| `WipeOut`          | deleted | deleted |

To remove everything, set it to `WipeOut` first:

```bash
$ kubectl patch db2 -n demo db2-quickstart --type=merge -p '{"spec":{"deletionPolicy":"WipeOut"}}'
db2.kubedb.com/db2-quickstart patched

$ kubectl delete db2 -n demo db2-quickstart
db2.kubedb.com "db2-quickstart" deleted from demo namespace

$ kubectl delete ns demo
namespace "demo" deleted
```

## Next Steps

- Run a [DB2 HADR cluster](/docs/guides/db2/clustering/hadr-cluster.md) with automatic failover.
- Learn about the [DB2 CRD](/docs/guides/db2/concepts/db2.md) and the [DB2Version CRD](/docs/guides/db2/concepts/catalog.md).
- Want to hack on KubeDB? Check our [contribution guidelines](/docs/CONTRIBUTING.md).
