---
title: DB2 CRD
menu:
  docs_{{ .version }}:
    identifier: guides-db2-concepts-db2
    name: DB2
    parent: guides-db2-concepts
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# DB2

## What is DB2

`DB2` is a Kubernetes `Custom Resource Definition` (CRD). It provides declarative configuration for an [IBM Db2](https://www.ibm.com/products/db2) database in a Kubernetes native way. You describe the database you want in a `DB2` object, and the KubeDB operator creates the Kubernetes objects for it.

## DB2 Spec

As with all other Kubernetes objects, a `DB2` needs `apiVersion`, `kind`, and `metadata` fields. It also needs a `.spec` section. Below is an example of an HADR cluster:

```yaml
apiVersion: kubedb.com/v1alpha2
kind: DB2
metadata:
  name: db2-hadr
  namespace: demo
spec:
  version: "11.5.8.0"
  replicas: 3
  hadr:
    databases:
      - name: TESTDB
        port: 55000
      - name: SALES
        port: 55001
    syncMode: NEARSYNC
    timeoutSeconds: 60
    peerWindowSeconds: 120
  authSecret:
    kind: Secret
    name: db2-hadr-auth
  storageType: Durable
  storage:
    storageClassName: standard
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 10Gi
  podTemplate:
    metadata:
      annotations:
        passMe: ToDatabasePod
    controller:
      annotations:
        passMe: ToPetSet
    spec:
      nodeSelector:
        kubernetes.io/os: linux
      containers:
        - name: db2
          resources:
            requests:
              cpu: 500m
              memory: 3Gi
  serviceTemplates:
    - alias: primary
      metadata:
        annotations:
          passMe: ToService
      spec:
        type: ClusterIP
        ports:
          - name: primary
            port: 50000
  healthChecker:
    periodSeconds: 10
    timeoutSeconds: 10
    failureThreshold: 3
    disableWriteCheck: false
  deletionPolicy: Delete
```

### spec.version

`spec.version` is a required field that specifies the name of the [DB2Version](/docs/guides/db2/concepts/catalog.md) where the docker images are specified. To see the available versions, run `kubectl get db2versions`.

### spec.replicas

`spec.replicas` specifies the number of Db2 pods. The default value is `1`.

| `spec.replicas` | Result                                                               |
|:---------------:|----------------------------------------------------------------------|
| `1`             | Standalone database                                                  |
| `2`             | HADR cluster with one primary and one principal standby              |
| `3` or `4`      | HADR cluster with one or two additional auxiliary standbys           |

The maximum is `4`, because Db2 supports up to three standbys.

### spec.hadr

`spec.hadr` configures High Availability Disaster Recovery (HADR) replication. If you don't set it and `spec.replicas` is `2` or more, KubeDB adds it with the default values. It is rejected when `spec.replicas` is `1`, because a standalone database has no standby to replicate to. So remove `spec.hadr` when you scale a cluster down to `1`. To learn how a cluster works, see the [HADR cluster guide](/docs/guides/db2/clustering/hadr-cluster.md).

> An older KubeDB version may have created a `DB2` with several pods and no `spec.hadr`. Each of those pods has its own separate database. KubeDB does not add `spec.hadr` there, because replication replaces the data on every pod except the primary. Back up the data that you need, then set `hadr: {}` yourself.

#### spec.hadr.databases

`spec.hadr.databases` lists the databases to replicate. If you leave it empty, KubeDB replicates `TESTDB`. All databases in the list are always primary on the same pod, and they fail over together.

- `name` is the name of the database: a letter followed by up to 7 letters or digits. It is stored in upper case. If the database does not exist, KubeDB creates it.
- `port` is the HADR port of the database. Every database needs its own port. If you don't set it, KubeDB uses the lowest free port, starting from `55000`. The port cannot be changed while the database is in the list. `50000` and `8080` are already in use and are rejected.

Databases that are not in the list are not replicated and are not available after a failover.

#### spec.hadr.syncMode

`spec.hadr.syncMode` is the replication mode of the principal standby. The default value is `NEARSYNC`.

| Mode         | A commit on the primary returns when                                             |
|--------------|----------------------------------------------------------------------------------|
| `SYNC`       | the log is on the disk of the primary and of the standby                         |
| `NEARSYNC`   | the log is on the disk of the primary and in the memory of the standby           |
| `ASYNC`      | the log is on the disk of the primary and has been handed to its network layer   |
| `SUPERASYNC` | the log is on the disk of the primary                                            |

Automatic failover needs `SYNC` or `NEARSYNC`. Auxiliary standbys always use `SUPERASYNC`, whatever you set here.

#### spec.hadr.timeoutSeconds

`spec.hadr.timeoutSeconds` is how long a member waits without hearing from its peer before it treats the connection as lost. The default value is `60`.

#### spec.hadr.peerWindowSeconds

`spec.hadr.peerWindowSeconds` is how long after losing the primary a standby can still take over without data loss. The default value is `120`. With `SYNC` and `NEARSYNC` it must be at least `timeoutSeconds + 60`.

#### spec.hadr.seed

`spec.hadr.seed.method` is how the databases are copied from the primary to a new standby. `Stream`, the default, is the only supported value.

### spec.authSecret

`spec.authSecret` is an optional field that points to the Secret with the credentials of the Db2 instance owner. If you don't set it, KubeDB creates a Secret named `<db2-name>-auth` with the user `db2inst1` and a random password.

To use your own password, create the Secret first. The `username` must be `db2inst1`, because that is the instance owner in the Db2 image:

```bash
$ kubectl create secret generic db2-custom-auth -n demo \
    --type=kubernetes.io/basic-auth \
    --from-literal=username=db2inst1 \
    --from-literal=password='Str0ngPassw0rd'
secret/db2-custom-auth created
```

Then refer to it in the `DB2` object:

```yaml
spec:
  authSecret:
    kind: Secret
    name: db2-custom-auth
    externallyManaged: true
```

With `externallyManaged: true`, KubeDB reads the Secret but never changes or deletes it. Do not use a semicolon (`;`) in the password.

### spec.storageType

`spec.storageType` specifies the type of storage. The default value is `Durable`, which stores the data in a PVC. With `Ephemeral` the data is stored in an `emptyDir` volume and is lost when the pod is deleted, so use it only for testing. `spec.storage` is optional then. If you set it, the requested size is the limit of the volume.

### spec.storage

`spec.storage` is required when `spec.storageType` is `Durable`. It is the specification of the PVC that is created for every pod.

- `spec.storage.storageClassName` is the StorageClass of the PVCs. If you don't set it, the default StorageClass of the cluster is used.
- `spec.storage.accessModes` are the access modes of the PVCs, usually `ReadWriteOnce`.
- `spec.storage.resources` is the amount of storage to request.

To learn more, see the Kubernetes documentation on [PersistentVolumeClaims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

### spec.podTemplate

`spec.podTemplate` is the template for the database pods. KubeDB passes it on to the PetSet that runs them.

> `spec.podTemplate.spec.containers` must have a container named `db2`, even if you don't want to change anything in it.

These fields are commonly used:

- `metadata.annotations`: annotations of the pods
- `controller.annotations`: annotations of the PetSet
- `spec.containers`: resources, environment variables and volume mounts of the containers
- `spec.nodeSelector`, `spec.tolerations`, `spec.podPlacementPolicy`: where the pods run
- `spec.imagePullSecrets`: Secrets to pull images from a private registry
- `spec.priorityClassName`: priority of the pods
- `spec.serviceAccountName`: see [below](#specpodtemplatespecserviceaccountname)

The KubeDB operator runs the `db2` container in privileged mode, which the Db2 image needs to set kernel parameters. Your cluster must allow privileged containers in the namespace of the database.

#### spec.podTemplate.spec.containers[].resources

`spec.podTemplate.spec.containers[].resources` specifies the compute resources of a container. To learn more, see the Kubernetes documentation on [managing resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).

#### spec.podTemplate.spec.serviceAccountName

`spec.podTemplate.spec.serviceAccountName` is an optional field that specifies the ServiceAccount of the pods. By default, KubeDB creates one with the same name as the `DB2` object, with a Role and a RoleBinding.

If you set your own ServiceAccount, you must create it yourself. KubeDB binds it to the Role that the pods need.

### spec.serviceTemplates

`spec.serviceTemplates` customizes the Services that KubeDB creates:

- `alias` identifies the Service. `primary` is the `<db2-name>` Service, which points to the primary. `standby` is the `<db2-name>-standby` Service of an HADR cluster, which points to the standbys.
- `metadata.annotations` are the annotations of the Service.
- `spec.type` is the type of the Service, such as `ClusterIP`, `NodePort` or `LoadBalancer`.
- `spec.ports` are the ports of the Service. This field is required in every template.

### spec.healthChecker

`spec.healthChecker` configures how KubeDB checks the health of the database:

- `periodSeconds` is how often to check. The default value is `10`.
- `timeoutSeconds` is the time limit of one check. The default value is `10`.
- `failureThreshold` is the number of failed checks in a row after which the database is `NotReady`. The default value is `3`.
- `disableWriteCheck` turns off the write test. The default value is `false`.

### spec.deletionPolicy

`spec.deletionPolicy` specifies what KubeDB does when you delete the `DB2` object. The default value is `Delete`.

| Behavior                 | Halt     | Delete   | WipeOut  |
|--------------------------|:--------:|:--------:|:--------:|
| Delete PetSet and pods   | &#10003; | &#10003; | &#10003; |
| Delete Services          | &#10003; | &#10003; | &#10003; |
| Delete PVCs              | &#10007; | &#10003; | &#10003; |
| Delete Secrets           | &#10007; | &#10007; | &#10003; |

`Halt` keeps the PVCs and the Secret, so that you can create the same `DB2` object again with its data.

`DoNotTerminate` blocks the deletion of the `DB2` object. To delete it, change `spec.deletionPolicy` first.

## DB2 Status

`status.phase` shows the overall state of the database:

| Phase          | Meaning                                                                                    |
|----------------|--------------------------------------------------------------------------------------------|
| `Provisioning` | KubeDB is creating the database                                                            |
| `Ready`        | The database accepts connections and writes. In an HADR cluster this refers to the primary |
| `Critical`     | The database accepts connections, but not every pod is ready                               |
| `NotReady`     | The database does not accept connections, or an HADR cluster has no primary                |

`status.conditions` has the details:

| Condition             | Meaning                                       |
|-----------------------|-----------------------------------------------|
| `ProvisioningStarted` | KubeDB has started to create the database     |
| `ReplicaReady`        | All pods are ready                            |
| `ArchiveLoggingReady` | Archive logging is on. Standalone only        |
| `AcceptingConnection` | The database accepts connections              |
| `Ready`               | The health checks pass                        |
| `Provisioned`         | The database was created successfully         |

An HADR cluster has [additional conditions](/docs/guides/db2/clustering/hadr-cluster.md#check-the-hadr-status) that describe the replication.

## Next Steps

- Deploy your first DB2 database by following the [quickstart guide](/docs/guides/db2/quickstart/quickstart.md).
- Run a [DB2 HADR cluster](/docs/guides/db2/clustering/hadr-cluster.md).
- Learn about the [DB2Version CRD](/docs/guides/db2/concepts/catalog.md).
- Want to hack on KubeDB? Check our [contribution guidelines](/docs/CONTRIBUTING.md).
