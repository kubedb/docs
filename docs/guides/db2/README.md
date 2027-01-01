---
title: DB2
menu:
  docs_{{ .version }}:
    identifier: guides-db2-readme
    name: DB2
    parent: guides-db2
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
url: /docs/{{ .version }}/guides/db2/
aliases:
  - /docs/{{ .version }}/guides/db2/README/
---

> New to KubeDB? Please start [here](/docs/README.md).

# Overview

[IBM Db2](https://www.ibm.com/products/db2) is a relational database for transactional and analytical workloads. KubeDB runs Db2 on Kubernetes through the `DB2` custom resource, either as a standalone database or as a High Availability Disaster Recovery (HADR) cluster with automatic failover.

## Supported DB2 Features

| Features                                                | Availability |
|---------------------------------------------------------|:------------:|
| Standalone                                              |   &#10003;   |
| Clustering (HADR), up to 3 standbys                     |   &#10003;   |
| Replication of multiple databases                       |   &#10003;   |
| Automatic failover and rejoin                           |   &#10003;   |
| Readable standbys                                       |   &#10003;   |
| Persistent volume                                       |   &#10003;   |
| Authentication Secret                                   |   &#10003;   |

## Supported DB2 Versions

KubeDB supports Db2 `11.5.8.0`, both standalone and as an HADR cluster. Run `kubectl get db2versions` to see the versions available in your cluster.

## User Guide

- [Quickstart Guide](/docs/guides/db2/quickstart/quickstart.md): run a standalone DB2 database with KubeDB.
- [Run a DB2 HADR cluster](/docs/guides/db2/clustering/hadr-cluster.md) with KubeDB.
- [Failover](/docs/guides/db2/failover/failover.md) in a DB2 HADR cluster.
- Detail concepts of the [DB2 object](/docs/guides/db2/concepts/db2.md).
- Detail concepts of the [DB2Version object](/docs/guides/db2/concepts/catalog.md).
- Want to hack on KubeDB? Check our [contribution guidelines](/docs/CONTRIBUTING.md).
