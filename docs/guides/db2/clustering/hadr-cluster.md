---
title: DB2 HADR Cluster Guide
menu:
  docs_{{ .version }}:
    identifier: guides-db2-clustering-hadr
    name: HADR Cluster
    parent: guides-db2-clustering
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# KubeDB - DB2 HADR Cluster

This tutorial will show you how to use KubeDB to run a Db2 High Availability Disaster Recovery (HADR) cluster.

## Before You Begin

- You need to have a Kubernetes cluster, and the `kubectl` command-line tool must be configured to communicate with your cluster. If you do not already have a cluster, you can create one by using [kind](https://kind.sigs.k8s.io/docs/user/quick-start/).

- Install the KubeDB operator in your cluster following the steps [here](/docs/setup/README.md). Include `--set global.featureGates.DB2=true` in the helm command to enable `DB2`.

- A [StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/) is required to run KubeDB. Check the available StorageClass in your cluster:

  ```bash
  $ kubectl get storageclass
  NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
  local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  39d
  ```

- To keep things isolated, this tutorial uses a separate namespace called `demo`.

  ```bash
  $ kubectl create ns demo
  namespace/demo created
  ```

> Note: YAML files used in this tutorial are stored in [docs/examples/db2/clustering](https://github.com/kubedb/docs/tree/{{< param "info.version" >}}/docs/examples/db2/clustering) folder in GitHub repository [kubedb/docs](https://github.com/kubedb/docs).

## How It Works

`spec.replicas` decides whether a `DB2` is standalone or clustered:

| `spec.replicas` | Result                                                                    |
|:---------------:|---------------------------------------------------------------------------|
| `1`             | Standalone database, no HADR                                              |
| `2`             | One primary and one principal standby                                     |
| `3` or `4`      | One primary, one principal standby and one or two auxiliary standbys      |

- The **primary** serves reads and writes. Pod `0` is the first primary.
- The **principal standby** replicates using `spec.hadr.syncMode`. It is the target of an automatic failover.
- **Auxiliary standbys** always replicate in `SUPERASYNC` mode. This is a Db2 rule. They stay in the `REMOTE_CATCHUP` state, never `PEER`.

Db2 replicates each database separately, so you list the databases to protect in `spec.hadr.databases`. KubeDB creates them on the primary, copies them to every standby, and always keeps all of them primary on the same pod.

> Always set `spec.hadr` when `spec.replicas` is `2` or more. `hadr: {}` is enough to use the defaults. Without `spec.hadr` the pods are created, but nothing is replicated between them.

## Find Available DB2 Versions

```bash
$ kubectl get db2versions
NAME       VERSION    DB_IMAGE                            DEPRECATED   AGE
11.5.8.0   11.5.8.0   docker.io/ibmcom/db2:11.5.8.0                    39d
```

KubeDB needs an init container image in the `DB2Version` to run Db2. Check that it is set:

```bash
$ kubectl get db2version 11.5.8.0 -o jsonpath='{.spec.initContainer.image}'
```

If this prints nothing, upgrade the KubeDB catalog.

## Deploy a DB2 HADR Cluster

Below is the `DB2` object created in this tutorial. To learn about all the fields, see the [DB2 concept](/docs/guides/db2/concepts/db2.md).

```yaml
apiVersion: kubedb.com/v1alpha2
kind: DB2
metadata:
  name: db2-hadr
  namespace: demo
spec:
  version: "11.5.8.0"
  replicas: 2
  hadr:
    databases:
      - name: TESTDB
      - name: SALES
    syncMode: NEARSYNC
    timeoutSeconds: 60
    peerWindowSeconds: 120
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
  deletionPolicy: WipeOut
```

Here,

- `spec.version` is the name of the `DB2Version` CR where the docker images are specified.
- `spec.replicas` is the number of Db2 pods. It can be at most `4`, because Db2 supports up to three standbys.
- `spec.hadr.databases` lists the databases to replicate. A name is a letter followed by up to 7 letters or digits. Each database gets its own HADR `port`, starting from `55000`. A port cannot be changed once set.
- `spec.hadr.syncMode` is the replication mode of the principal standby: `SYNC`, `NEARSYNC` (default), `ASYNC` or `SUPERASYNC`. Use `SYNC` or `NEARSYNC` if you need failover without data loss.
- `spec.hadr.timeoutSeconds` is how long a member waits without hearing from its peer before it treats the connection as lost. The default is `60`.
- `spec.hadr.peerWindowSeconds` is how long after losing the primary a standby can still take over without data loss. With `SYNC` and `NEARSYNC` it must be at least `timeoutSeconds + 60`. The default is `120`.
- `spec.storage` specifies the PVC that is created for every pod.
- `spec.deletionPolicy` controls what happens to the resources when the `DB2` object is deleted. `WipeOut` also deletes the PVCs and Secrets.

> `spec.hadr` is rejected when `spec.replicas` is `1`, because a standalone database has no standby to replicate to.

Let's create the `DB2` object:

```bash
$ kubectl create -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/examples/db2/clustering/db2-hadr.yaml
db2.kubedb.com/db2-hadr created
```

## Wait for the Cluster

`STATUS` becomes `Ready` once the primary accepts connections. The standbys are still being copied at this point, so also wait for the `HADRPeer` condition, which says that every standby has caught up:

```bash
$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer --timeout=20m
db2.kubedb.com/db2-hadr condition met
```

This takes several minutes. Db2 sets up each instance first, and then the databases are copied to the standby one at a time.

KubeDB creates the following resources:

```bash
$ kubectl get db2,petset,pod,svc,secret,pvc,lease -n demo
NAME                      TYPE                  VERSION    STATUS   AGE
db2.kubedb.com/db2-hadr   kubedb.com/v1alpha2   11.5.8.0   Ready    4m47s

NAME                                    DESIRED   READY   AGE
petset.apps.k8s.appscode.com/db2-hadr   2         2       4m47s

NAME             READY   STATUS    RESTARTS   AGE
pod/db2-hadr-0   2/2     Running   0          4m47s
pod/db2-hadr-1   2/2     Running   0          4m43s

NAME                       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                                  AGE
service/db2-hadr           ClusterIP   10.43.228.151   <none>        50000/TCP                                4m47s
service/db2-hadr-pods      ClusterIP   None            <none>        50000/TCP,8080/TCP,55000/TCP,55001/TCP   4m47s
service/db2-hadr-standby   ClusterIP   10.43.240.48    <none>        50000/TCP                                4m47s

NAME                   TYPE                       DATA   AGE
secret/db2-hadr-auth   kubernetes.io/basic-auth   2      4m47s

NAME                                        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/db2-data-db2-hadr-0   Bound    pvc-4f62b374-a207-4f90-864e-c58dbca7deb2   10Gi       RWO            local-path     <unset>                 4m47s
persistentvolumeclaim/db2-data-db2-hadr-1   Bound    pvc-ea4df05e-4467-4fab-bee4-b62f3bcfec0e   10Gi       RWO            local-path     <unset>                 4m43s

NAME                                              HOLDER       AGE
lease.coordination.k8s.io/db2-hadr-hadr-primary   db2-hadr-0   3m3s
```

- `db2-hadr` always points to the primary. Use it for reads and writes.
- `db2-hadr-standby` points to the standbys. Use it for read-only traffic.
- `db2-hadr-pods` is the governing service of the pods.
- The `db2-hadr-hadr-primary` lease records which pod is the primary. KubeDB uses it to make sure there is never more than one.

## Check the HADR Status

The pods are labelled with their role:

```bash
$ kubectl get pods -n demo -L kubedb.com/role
NAME         READY   STATUS    RESTARTS   AGE     ROLE
db2-hadr-0   2/2     Running   0          4m47s   primary
db2-hadr-1   2/2     Running   0          4m43s   standby
```

The conditions of the `DB2` object describe the replication:

```bash
$ kubectl get db2 -n demo db2-hadr -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}' | grep HADR
HADRPrimary=True Elected: db2-hadr-0
HADRConfigured=True Configured: HADR configured on primary db2-hadr-0 for TESTDB, SALES
HADRUnreplicatedDatabases=False AllReplicated: every database is in spec.hadr.databases
HADRPeer=True Peer: primary db2-hadr-0; TESTDB, SALES: all standbys connected and caught up
HADRStandbySeeded=True Seeded: every standby is restored and rollforward-pending
```

| Condition                   | Meaning                                                                                              |
|-----------------------------|------------------------------------------------------------------------------------------------------|
| `HADRPrimary`               | The pod that is the primary                                                                          |
| `HADRPeer`                  | `True` when every standby is connected and caught up. Otherwise the message says what is missing     |
| `HADRUnreplicatedDatabases` | `True` when a database exists on the primary but is not in `spec.hadr.databases`                      |
| `HADRDataLossAccepted`      | Set after a [forced failover](/docs/guides/db2/failover/failover.md#forced-failover)                  |

You can also ask Db2 itself:

```bash
$ kubectl exec -n demo db2-hadr-1 -c db2 -- su - db2inst1 -c "db2pd -db TESTDB -hadr" | grep -E "HADR_ROLE|HADR_STATE|HADR_CONNECT_STATUS "
                            HADR_ROLE = STANDBY
                           HADR_STATE = PEER
                  HADR_CONNECT_STATUS = CONNECTED
```

## Insert and Replicate Data

Create a table and insert some rows on the primary:

```bash
$ kubectl exec -it -n demo db2-hadr-0 -c db2 -- su - db2inst1
$ db2 connect to TESTDB
$ db2 "create table ledger (id int not null primary key, note varchar(40))"
DB20000I  The SQL command completed successfully.
$ db2 "insert into ledger values (1,'one'),(2,'two'),(3,'three')"
DB20000I  The SQL command completed successfully.
$ exit
```

Read them from the standby:

```bash
$ kubectl exec -it -n demo db2-hadr-1 -c db2 -- su - db2inst1
$ db2 connect to TESTDB
$ db2 -x "select count(*), max(id) from ledger"
          3           3
```

The standby is read-only, so a write is refused:

```bash
$ db2 "insert into ledger values (77,'x')"
SQL1773N  The statement or command failed because it requires functionality
that is not supported on a read-enabled HADR standby database. Reason code =
"5".
$ exit
```

## Connect to the Cluster

Get the credentials from the `db2-hadr-auth` Secret:

```bash
$ kubectl get secret -n demo db2-hadr-auth -o jsonpath='{.data.username}' | base64 -d
$ kubectl get secret -n demo db2-hadr-auth -o jsonpath='{.data.password}' | base64 -d
```

From inside the Kubernetes cluster, applications connect to `db2-hadr.demo.svc:50000`. After a failover this address points to the new primary. Existing connections are dropped, so applications must reconnect.

## Add or Remove a Replicated Database

To replicate another database, add its name to `spec.hadr.databases`. KubeDB creates the database on the primary, if it does not exist, and copies it to every standby. The patch replaces the whole list, so it must also have the databases that are already there:

```bash
$ kubectl patch db2 -n demo db2-hadr --type=merge -p '{"spec":{"hadr":{"databases":[{"name":"TESTDB"},{"name":"SALES"},{"name":"HR"}]}}}'
db2.kubedb.com/db2-hadr patched

$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer=false --timeout=5m
db2.kubedb.com/db2-hadr condition met

$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer --timeout=20m
db2.kubedb.com/db2-hadr condition met

$ kubectl exec -n demo db2-hadr-1 -c db2 -- su - db2inst1 -c "db2pd -db HR -hadr" | grep -E "HADR_ROLE|HADR_STATE|HADR_CONNECT_STATUS "
                            HADR_ROLE = STANDBY
                           HADR_STATE = PEER
                  HADR_CONNECT_STATUS = CONNECTED
```

When you remove a name from the list, KubeDB stops replicating that database. Its data stays on the primary, and the copies on the standbys are dropped:

```bash
$ kubectl patch db2 -n demo db2-hadr --type=merge -p '{"spec":{"hadr":{"databases":[{"name":"TESTDB"},{"name":"SALES"}]}}}'
db2.kubedb.com/db2-hadr patched

$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRUnreplicatedDatabases --timeout=5m
db2.kubedb.com/db2-hadr condition met

$ kubectl get db2 -n demo db2-hadr -o jsonpath='{.status.conditions[?(@.type=="HADRUnreplicatedDatabases")].message}{"\n"}'
HR is not HADR-protected and will not survive a failover; add to spec.hadr.databases to protect
```

A database that you create by hand with `db2 create database` is **not** replicated either, and is not available after a failover. KubeDB lists all such databases in the `HADRUnreplicatedDatabases` condition.

## Scale the Cluster

To add an auxiliary standby, increase `spec.replicas`:

```bash
$ kubectl patch db2 -n demo db2-hadr --type=merge -p '{"spec":{"replicas":3}}'
db2.kubedb.com/db2-hadr patched
```

The `HADRPeer` condition turns `False` while the databases are copied to the new pod, and `True` again when it has caught up. The primary and the existing standby keep working:

```bash
$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer=false --timeout=5m
db2.kubedb.com/db2-hadr condition met

$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer --timeout=20m
db2.kubedb.com/db2-hadr condition met

$ kubectl get pods -n demo -L kubedb.com/role
NAME         READY   STATUS    RESTARTS   AGE     ROLE
db2-hadr-0   2/2     Running   0          8m43s   primary
db2-hadr-1   2/2     Running   0          8m39s   standby
db2-hadr-2   2/2     Running   0          3m52s   standby
```

The new pod is an auxiliary standby, so it replicates in `SUPERASYNC` mode and stays in `REMOTE_CATCHUP`:

```bash
$ kubectl exec -n demo db2-hadr-2 -c db2 -- su - db2inst1 -c "db2pd -db TESTDB -hadr" | grep -E "HADR_ROLE|HADR_STATE|HADR_SYNCMODE|HADR_CONNECT_STATUS "
                            HADR_ROLE = STANDBY
                        HADR_SYNCMODE = SUPERASYNC
                           HADR_STATE = REMOTE_CATCHUP
                  HADR_CONNECT_STATUS = CONNECTED
```

Scale back to two pods:

```bash
$ kubectl patch db2 -n demo db2-hadr --type=merge -p '{"spec":{"replicas":2}}'
db2.kubedb.com/db2-hadr patched

$ kubectl wait pod -n demo db2-hadr-2 --for=delete --timeout=5m
pod/db2-hadr-2 condition met

$ kubectl wait db2 -n demo db2-hadr --for=condition=HADRPeer --timeout=10m
db2.kubedb.com/db2-hadr condition met
```

> KubeDB always removes the pod with the highest number. Do not scale down while that pod is the primary. Its PVC is kept and is used again if you scale up later.

## Cleaning Up

If you want to continue with the [failover guide](/docs/guides/db2/failover/failover.md), keep the cluster.

To clean up the Kubernetes resources created by this tutorial, run:

```bash
$ kubectl delete db2 -n demo db2-hadr
db2.kubedb.com "db2-hadr" deleted
$ kubectl delete ns demo
namespace "demo" deleted
```

## Next Steps

- Learn how [failover](/docs/guides/db2/failover/failover.md) works in a DB2 HADR cluster.
- Want to hack on KubeDB? Check our [contribution guidelines](/docs/CONTRIBUTING.md).
