---
title: DB2Version CRD
menu:
  docs_{{ .version }}:
    identifier: guides-db2-concepts-catalog
    name: DB2Version
    parent: guides-db2-concepts
    weight: 20
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# DB2Version

## What is DB2Version

`DB2Version` is a Kubernetes `Custom Resource Definition` (CRD). It specifies the docker images that KubeDB uses to run a [Db2](https://www.ibm.com/products/db2) database.

When you install KubeDB, a `DB2Version` custom resource is created for every supported Db2 version. You set the name of a `DB2Version` in the `spec.version` field of a [DB2](/docs/guides/db2/concepts/db2.md) object, and KubeDB uses the images from it.

Because the images are kept in a separate resource, they can be changed independently of the KubeDB operator. You can also point a `DB2Version` at images in your own registry.

`DB2Version` is a cluster-scoped resource. Its short name is `db2v`.

## DB2Version Specification

As with all other Kubernetes objects, a `DB2Version` needs `apiVersion`, `kind`, and `metadata` fields. It also needs a `.spec` section.

```yaml
apiVersion: catalog.kubedb.com/v1alpha1
kind: DB2Version
metadata:
  name: 11.5.8.0
spec:
  coordinator:
    image: ghcr.io/kubedb/db2-coordinator:v0.11.0
  db:
    image: docker.io/ibmcom/db2:11.5.8.0
  initContainer:
    image: ghcr.io/kubedb/db2-init:v2026.12.24
  version: 11.5.8.0
```

The image tags depend on your KubeDB release. To see the ones in your cluster, run `kubectl get db2version 11.5.8.0 -o yaml`.

### metadata.name

`metadata.name` is a required field that specifies the name of the `DB2Version`. This is the name you set in the `spec.version` field of a [DB2](/docs/guides/db2/concepts/db2.md) object.

### spec.version

`spec.version` is a required field that specifies the original version of the Db2 database in the image of `spec.db.image`.

### spec.db.image

`spec.db.image` is a required field that specifies the image of the `db2` container, which runs the Db2 instance.

### spec.coordinator.image

`spec.coordinator.image` is a required field that specifies the image of the `db2-coordinator` container. It runs next to Db2 in every pod. The KubeDB operator uses it to check the health of the database and, in an HADR cluster, to set up replication and failover.

### spec.initContainer.image

`spec.initContainer.image` specifies the image of the `db2-init` init container. It copies the scripts that the coordinator runs into the pod. Both standalone databases and HADR clusters need it. If it is not set, KubeDB does not create the database pods.

### spec.deprecated

`spec.deprecated` is an optional field that marks a version as obsolete. The default value is `false`. Avoid deprecated versions for new databases.

## Next Steps

- Learn about the [DB2 CRD](/docs/guides/db2/concepts/db2.md).
- Deploy your first DB2 database by following the [quickstart guide](/docs/guides/db2/quickstart/quickstart.md).
