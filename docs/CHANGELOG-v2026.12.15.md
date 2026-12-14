---
title: Changelog | KubeDB
description: Changelog
menu:
  docs_{{.version}}:
    identifier: changelog-kubedb-v2026.12.15
    name: Changelog-v2026.12.15
    parent: welcome
    weight: 20261215
product_name: kubedb
menu_name: docs_{{.version}}
section_menu_id: welcome
url: /docs/{{.version}}/welcome/changelog-v2026.12.15/
aliases:
  - /docs/{{.version}}/CHANGELOG-v2026.12.15/
---

# KubeDB v2026.12.15 (2026-12-14)


## [kubedb/aerospike](https://github.com/kubedb/aerospike)

### [v0.6.0](https://github.com/kubedb/aerospike/releases/tag/v0.6.0)

- [0fa207d0](https://github.com/kubedb/aerospike/commit/0fa207d0) Prepare for release v0.6.0 (#21)



## [kubedb/apimachinery](https://github.com/kubedb/apimachinery)

### [v0.70.0](https://github.com/kubedb/apimachinery/releases/tag/v0.70.0)

- [4b4538f2](https://github.com/kubedb/apimachinery/commit/4b4538f2d) Update for release KubeStash@v2026.12.15 (#1977)
- [47690af9](https://github.com/kubedb/apimachinery/commit/47690af91) Update go deps
- [b554e610](https://github.com/kubedb/apimachinery/commit/b554e6105) Update monitoring agent api
- [c7d04502](https://github.com/kubedb/apimachinery/commit/c7d04502e) Add Redis DC-DR (#1972)
- [242fa8ad](https://github.com/kubedb/apimachinery/commit/242fa8add) make gen fmt lint
- [5b47c8fb](https://github.com/kubedb/apimachinery/commit/5b47c8fba) Fix Oracle DataGuard replicas validation message (#1976)
- [6052872d](https://github.com/kubedb/apimachinery/commit/6052872d4) Validate MaxScale replicas in MariaDB replication webhook (#1975)
- [5fc450b4](https://github.com/kubedb/apimachinery/commit/5fc450b42) Derive log retention period from RetentionPolicy (#1974)
- [4dd83426](https://github.com/kubedb/apimachinery/commit/4dd834267) Add redis PITR (#1955)
- [454cb6f3](https://github.com/kubedb/apimachinery/commit/454cb6f35) Add maxscale service template alias for MariaDB (#1965)
- [7cae4b1f](https://github.com/kubedb/apimachinery/commit/7cae4b1ff) DC-DR shared integration branch (do not merge) (#1950)
- [67cfcc04](https://github.com/kubedb/apimachinery/commit/67cfcc04b) Add innoDBCluster MySQL update constraints (#1973)
- [474385db](https://github.com/kubedb/apimachinery/commit/474385dbf) qdrant init spec changed to restore (#1959)
- [fe694e37](https://github.com/kubedb/apimachinery/commit/fe694e372) Reject Milvus init containers without an image and internal meta storage without Etcd (#1971)
- [5007bb86](https://github.com/kubedb/apimachinery/commit/5007bb86d) Postgres DC-DR: all coordinator API changes in one branch (#1964)
- [3bef9db0](https://github.com/kubedb/apimachinery/commit/3bef9db04) Reject Postgres version upgrades that drop bundled extensions (#1970)
- [5404af32](https://github.com/kubedb/apimachinery/commit/5404af325) Add DocumentDB archiver CRD helper (#1960)
- [27e4b4a8](https://github.com/kubedb/apimachinery/commit/27e4b4a8e) Allow Kafka external access on 3.x, let primary and broker templates be set independently (#1962)



## [kubedb/autoscaler](https://github.com/kubedb/autoscaler)

### [v0.55.0](https://github.com/kubedb/autoscaler/releases/tag/v0.55.0)

- [df9d2b9a](https://github.com/kubedb/autoscaler/commit/df9d2b9a9) Prepare for release v0.55.0 (#324)



## [kubedb/cassandra](https://github.com/kubedb/cassandra)

### [v0.23.0](https://github.com/kubedb/cassandra/releases/tag/v0.23.0)

- [900ebe38](https://github.com/kubedb/cassandra/commit/900ebe38) Prepare for release v0.23.0 (#113)



## [kubedb/cassandra-medusa-plugin](https://github.com/kubedb/cassandra-medusa-plugin)

### [v0.17.0](https://github.com/kubedb/cassandra-medusa-plugin/releases/tag/v0.17.0)

- [1dd2a500](https://github.com/kubedb/cassandra-medusa-plugin/commit/1dd2a500) Prepare for release v0.17.0 (#51)



## [kubedb/cli](https://github.com/kubedb/cli)

### [v0.70.0](https://github.com/kubedb/cli/releases/tag/v0.70.0)

- [048ea24a](https://github.com/kubedb/cli/commit/048ea24ae) Prepare for release v0.70.0 (#850)
- [53bf7a87](https://github.com/kubedb/cli/commit/53bf7a872) Add kubectl dba adopt milvus: adopt a running Milvus in place (#847)



## [kubedb/clickhouse](https://github.com/kubedb/clickhouse)

### [v0.25.0](https://github.com/kubedb/clickhouse/releases/tag/v0.25.0)

- [28973b17](https://github.com/kubedb/clickhouse/commit/28973b17) Prepare for release v0.25.0 (#149)
- [8d2f9b22](https://github.com/kubedb/clickhouse/commit/8d2f9b22) Fix DB NotReady issue when DisableSecurity is True (#148)
- [1528aa9e](https://github.com/kubedb/clickhouse/commit/1528aa9e) Pin the shared DC-DR apimachinery (dc-dr-shared d43b8711) (#147)
- [d0063166](https://github.com/kubedb/clickhouse/commit/d0063166) Add branched mode for KubeDB Courier Branch (#121)
- [053d452a](https://github.com/kubedb/clickhouse/commit/053d452a) Look up PITR snapshots in the repository namespace (#146)
- [6c6d1c82](https://github.com/kubedb/clickhouse/commit/6c6d1c82) Set snapshot namespace in PITR RestoreSession data source (#145)



## [kubedb/clickhouse-backup-plugin](https://github.com/kubedb/clickhouse-backup-plugin)

### [v0.7.0](https://github.com/kubedb/clickhouse-backup-plugin/releases/tag/v0.7.0)

- [e39d4f14](https://github.com/kubedb/clickhouse-backup-plugin/commit/e39d4f14) Prepare for release v0.7.0 (#40)



## [kubedb/clickhouse-coordinator](https://github.com/kubedb/clickhouse-coordinator)

### [v0.2.0](https://github.com/kubedb/clickhouse-coordinator/releases/tag/v0.2.0)




## [kubedb/courier](https://github.com/kubedb/courier)

### [v0.10.0](https://github.com/kubedb/courier/releases/tag/v0.10.0)

- [ed0dcbe](https://github.com/kubedb/courier/commit/ed0dcbe) Prepare for release v0.10.0 (#69)
- [18eb0eb](https://github.com/kubedb/courier/commit/18eb0eb) courier: add ClickHouse Branch engine (distributed) (#40)
- [6cd6c4f](https://github.com/kubedb/courier/commit/6cd6c4f) courier: add Oracle Branch engine (#36)
- [c8906e8](https://github.com/kubedb/courier/commit/c8906e8) executor: never retry the MSSQL precheck Job (#68)



## [kubedb/crd-manager](https://github.com/kubedb/crd-manager)

### [v0.25.0](https://github.com/kubedb/crd-manager/releases/tag/v0.25.0)

- [3296a50b](https://github.com/kubedb/crd-manager/commit/3296a50b) Prepare for release v0.25.0 (#164)



## [kubedb/db-client-go](https://github.com/kubedb/db-client-go)

### [v0.25.0](https://github.com/kubedb/db-client-go/releases/tag/v0.25.0)

- [d1b1f158](https://github.com/kubedb/db-client-go/commit/d1b1f158) Prepare for release v0.25.0 (#279)
- [e49b14b9](https://github.com/kubedb/db-client-go/commit/e49b14b9) Add the Elasticsearch/OpenSearch and RabbitMQ DC-DR clients (#276)



## [kubedb/db2](https://github.com/kubedb/db2)

### [v0.11.0](https://github.com/kubedb/db2/releases/tag/v0.11.0)

- [7dbd376b](https://github.com/kubedb/db2/commit/7dbd376b) Prepare for release v0.11.0 (#49)



## [kubedb/db2-coordinator](https://github.com/kubedb/db2-coordinator)

### [v0.11.0](https://github.com/kubedb/db2-coordinator/releases/tag/v0.11.0)

- [e5c8b65](https://github.com/kubedb/db2-coordinator/commit/e5c8b65) Prepare for release v0.11.0 (#26)



## [kubedb/documentdb](https://github.com/kubedb/documentdb)

### [v0.7.0](https://github.com/kubedb/documentdb/releases/tag/v0.7.0)

- [7ec1e3c5](https://github.com/kubedb/documentdb/commit/7ec1e3c5) Prepare for release v0.7.0 (#58)
- [d4783ac2](https://github.com/kubedb/documentdb/commit/d4783ac2) Drop RestoreSession watch so KubeStash stays optional (#57)



## [kubedb/documentdb-coordinator](https://github.com/kubedb/documentdb-coordinator)

### [v0.6.0](https://github.com/kubedb/documentdb-coordinator/releases/tag/v0.6.0)

- [a73012f](https://github.com/kubedb/documentdb-coordinator/commit/a73012f) Prepare for release v0.6.0 (#18)



## [kubedb/documentdb-csi-snapshotter-plugin](https://github.com/kubedb/documentdb-csi-snapshotter-plugin)

### [v0.4.0](https://github.com/kubedb/documentdb-csi-snapshotter-plugin/releases/tag/v0.4.0)

- [49f6654](https://github.com/kubedb/documentdb-csi-snapshotter-plugin/commit/49f6654) Prepare for release v0.4.0 (#4)



## [kubedb/druid](https://github.com/kubedb/druid)

### [v0.25.0](https://github.com/kubedb/druid/releases/tag/v0.25.0)

- [541aeed2](https://github.com/kubedb/druid/commit/541aeed2) Prepare for release v0.25.0 (#162)



## [kubedb/elasticsearch](https://github.com/kubedb/elasticsearch)

### [v0.70.0](https://github.com/kubedb/elasticsearch/releases/tag/v0.70.0)

- [a7695258](https://github.com/kubedb/elasticsearch/commit/a76952581) Prepare for release v0.70.0 (#846)
- [ce70cb73](https://github.com/kubedb/elasticsearch/commit/ce70cb730) Add Elasticsearch cross data center disaster recovery (DC-DR) substrate (#823)



## [kubedb/elasticsearch-coordinator](https://github.com/kubedb/elasticsearch-coordinator)

### [v0.2.0](https://github.com/kubedb/elasticsearch-coordinator/releases/tag/v0.2.0)

- [0c525c43](https://github.com/kubedb/elasticsearch-coordinator/commit/0c525c43) Prepare for release v0.2.0 (#3)



## [kubedb/elasticsearch-restic-plugin](https://github.com/kubedb/elasticsearch-restic-plugin)

### [v0.33.0](https://github.com/kubedb/elasticsearch-restic-plugin/releases/tag/v0.33.0)

- [89303050](https://github.com/kubedb/elasticsearch-restic-plugin/commit/89303050) Prepare for release v0.33.0 (#114)



## [kubedb/etcd](https://github.com/kubedb/etcd)

### [v0.4.0](https://github.com/kubedb/etcd/releases/tag/v0.4.0)

- [e3c8a265](https://github.com/kubedb/etcd/commit/e3c8a265) Prepare for release v0.4.0 (#14)



## [kubedb/etcd-restic-plugin](https://github.com/kubedb/etcd-restic-plugin)

### [v0.4.0](https://github.com/kubedb/etcd-restic-plugin/releases/tag/v0.4.0)

- [122a491](https://github.com/kubedb/etcd-restic-plugin/commit/122a491) Prepare for release v0.4.0 (#6)



## [kubedb/gitops](https://github.com/kubedb/gitops)

### [v0.18.0](https://github.com/kubedb/gitops/releases/tag/v0.18.0)

- [9a1b7874](https://github.com/kubedb/gitops/commit/9a1b7874) Prepare for release v0.18.0 (#103)



## [kubedb/hanadb](https://github.com/kubedb/hanadb)

### [v0.11.0](https://github.com/kubedb/hanadb/releases/tag/v0.11.0)

- [59ad1907](https://github.com/kubedb/hanadb/commit/59ad1907) Prepare for release v0.11.0 (#70)



## [kubedb/hanadb-coordinator](https://github.com/kubedb/hanadb-coordinator)

### [v0.10.0](https://github.com/kubedb/hanadb-coordinator/releases/tag/v0.10.0)

- [d5f24a77](https://github.com/kubedb/hanadb-coordinator/commit/d5f24a77) Prepare for release v0.10.0 (#28)



## [kubedb/hazelcast](https://github.com/kubedb/hazelcast)

### [v0.16.0](https://github.com/kubedb/hazelcast/releases/tag/v0.16.0)

- [09d47a95](https://github.com/kubedb/hazelcast/commit/09d47a95) Prepare for release v0.16.0 (#74)



## [kubedb/ignite](https://github.com/kubedb/ignite)

### [v0.17.0](https://github.com/kubedb/ignite/releases/tag/v0.17.0)

- [4a7fd049](https://github.com/kubedb/ignite/commit/4a7fd049) Prepare for release v0.17.0 (#82)



## [kubedb/installer](https://github.com/kubedb/installer)

### [v2026.12.15](https://github.com/kubedb/installer/releases/tag/v2026.12.15)

- [c71cba6b](https://github.com/kubedb/installer/commit/c71cba6be) Prepare for release v2026.12.15 (#2519)
- [9c2d0be8](https://github.com/kubedb/installer/commit/9c2d0be8f) Skip chart-packer/image-packer download if already on PATH; drop debug output (#2517)
- [8aa5a001](https://github.com/kubedb/installer/commit/8aa5a0013) Add temporary diagnostics to install-chart-packer (#2516)
- [de4c8479](https://github.com/kubedb/installer/commit/de4c8479a) Revert Redis PITR Broken Changes (#2515)
- [4ec89489](https://github.com/kubedb/installer/commit/4ec894899) Update redis-init to 0.13.0
- [779f2e35](https://github.com/kubedb/installer/commit/779f2e356) MySQL, MariaDB Init Docker Tag Update (#2513)
- [552264a1](https://github.com/kubedb/installer/commit/552264a19) remove redis courier (#2512)
- [5153ab63](https://github.com/kubedb/installer/commit/5153ab635) Regenerate catalog after merging pending PRs (#2510)
- [ab6a5273](https://github.com/kubedb/installer/commit/ab6a5273a) Add coordinator image to ClickHouse 26.8.57 and RabbitMQ 4.2.9, 4.3.8, 4.4.1
- [b888ded7](https://github.com/kubedb/installer/commit/b888ded7a) Add ClickHouse 26.8.57 and RabbitMq 4.2.9, 4.3.8, 4..4.1 catalog version (#2508)
- [adbee012](https://github.com/kubedb/installer/commit/adbee012d) Add DocumentDB pg17-1.2.0 and Milvus 3.0.7 catalog versions (#2507)
- [5d5950ea](https://github.com/kubedb/installer/commit/5d5950eaf) Stop ignoring documentdb-csi-snapshotter-plugin image in chart checks (#2501)
- [b0bba286](https://github.com/kubedb/installer/commit/b0bba2867) Add Redis migration to the courier chart, RBAC and version catalog (#2496)
- [535ac769](https://github.com/kubedb/installer/commit/535ac769d) Add MongoDB 9.0.8, 8.3.17, 8.0.38, 7.0.48 (official + Percona) (#2494)
- [868fc267](https://github.com/kubedb/installer/commit/868fc2672) add redis pitr (#2483)
- [308dd612](https://github.com/kubedb/installer/commit/308dd612b) Expose Milvus logical restore filters and timeouts in KubeStash (#2479)
- [2b40e11d](https://github.com/kubedb/installer/commit/2b40e11d7) Update cve report (#2472)
- [d4706717](https://github.com/kubedb/installer/commit/d47067170) Add DC-DR coordinator image to current Elasticsearch and RabbitMQ versions (#2509)
- [c99f0924](https://github.com/kubedb/installer/commit/c99f09240) Postgres DC-DR: restore task on current master (#2492)
- [deb9ca0c](https://github.com/kubedb/installer/commit/deb9ca0c6) Add elasticsearch 8.19.26, opensearch 3.10.1 and druid 39.0.0 catalog versions (#2504)
- [6b769530](https://github.com/kubedb/installer/commit/6b7695309) Add PerconaXtraDB 9.7.2 catalog version (#2505)
- [427291e9](https://github.com/kubedb/installer/commit/427291e98) Add SingleStore 9.0.49 catalog version (#2503)
- [f5e41d7f](https://github.com/kubedb/installer/commit/f5e41d7f3) Add MariaDB 13.1.2 catalog version (#2506)
- [9752eb18](https://github.com/kubedb/installer/commit/9752eb180) Update MySQL Version Upgrade Constraints (#2502)
- [f639fed5](https://github.com/kubedb/installer/commit/f639fed5c) Add Qdrant 1.20.3 and Kafka 4.4.0 catalog versions (#2500)
- [91e5387a](https://github.com/kubedb/installer/commit/91e5387a1) Update orcale initContainer tag (#2499)
- [dc599d1d](https://github.com/kubedb/installer/commit/dc599d1dd) add qdrant csi snapshotter plugin (#2484)
- [29e7bb61](https://github.com/kubedb/installer/commit/29e7bb61d) Add Postgres 19.0 catalog version (#2497)



## [kubedb/kibana](https://github.com/kubedb/kibana)

### [v0.46.0](https://github.com/kubedb/kibana/releases/tag/v0.46.0)

- [c6c3fc99](https://github.com/kubedb/kibana/commit/c6c3fc99) Prepare for release v0.46.0 (#195)



## [kubedb/kubedb-manifest-plugin](https://github.com/kubedb/kubedb-manifest-plugin)

### [v0.33.0](https://github.com/kubedb/kubedb-manifest-plugin/releases/tag/v0.33.0)

- [beb8b13e](https://github.com/kubedb/kubedb-manifest-plugin/commit/beb8b13e) Prepare for release v0.33.0 (#153)
- [4f963483](https://github.com/kubedb/kubedb-manifest-plugin/commit/4f963483) Skip the config Secret in Postgres manifest backup when configuration is inline-only (#151)



## [kubedb/kubedb-verifier](https://github.com/kubedb/kubedb-verifier)

### [v0.21.0](https://github.com/kubedb/kubedb-verifier/releases/tag/v0.21.0)

- [99f36cd0](https://github.com/kubedb/kubedb-verifier/commit/99f36cd0) Prepare for release v0.21.0 (#65)



## [kubedb/mariadb](https://github.com/kubedb/mariadb)

### [v0.54.0](https://github.com/kubedb/mariadb/releases/tag/v0.54.0)

- [032f914e](https://github.com/kubedb/mariadb/commit/032f914e5) Prepare for release v0.54.0 (#446)
- [235ee083](https://github.com/kubedb/mariadb/commit/235ee0838) Derive log retention period from the archiver's RetentionPolicy (#444)
- [221abe48](https://github.com/kubedb/mariadb/commit/221abe48b) Fix nil pointer panic when MariaDBArchiver has no manifestBackup (#445)
- [0d13ee35](https://github.com/kubedb/mariadb/commit/0d13ee35e) Use the maxscale service template alias for the MaxScale Service (#442)
- [2471592b](https://github.com/kubedb/mariadb/commit/2471592b5) DC-DR: MariaDB Galera across data centers (per-DC PetSets, spoke delivery, DR status) (#443)
- [a960ef58](https://github.com/kubedb/mariadb/commit/a960ef583) Look up PITR snapshots in the repository namespace (#441)
- [9eec1912](https://github.com/kubedb/mariadb/commit/9eec19123) Fix cross-namespace PITR restore (#440)



## [kubedb/mariadb-archiver](https://github.com/kubedb/mariadb-archiver)

### [v0.30.0](https://github.com/kubedb/mariadb-archiver/releases/tag/v0.30.0)

- [dfc71a4a](https://github.com/kubedb/mariadb-archiver/commit/dfc71a4a) Prepare for release v0.30.0 (#111)



## [kubedb/mariadb-coordinator](https://github.com/kubedb/mariadb-coordinator)

### [v0.50.0](https://github.com/kubedb/mariadb-coordinator/releases/tag/v0.50.0)

- [a0fa9259](https://github.com/kubedb/mariadb-coordinator/commit/a0fa9259) Prepare for release v0.50.0 (#195)
- [6d3bf6fd](https://github.com/kubedb/mariadb-coordinator/commit/6d3bf6fd) DC-DR: fail-closed fence, cross-DC Galera channel and safe handover (#194)



## [kubedb/mariadb-csi-snapshotter-plugin](https://github.com/kubedb/mariadb-csi-snapshotter-plugin)

### [v0.30.0](https://github.com/kubedb/mariadb-csi-snapshotter-plugin/releases/tag/v0.30.0)

- [6ff2f013](https://github.com/kubedb/mariadb-csi-snapshotter-plugin/commit/6ff2f013) Prepare for release v0.30.0 (#91)



## [kubedb/mariadb-restic-plugin](https://github.com/kubedb/mariadb-restic-plugin)

### [v0.28.0](https://github.com/kubedb/mariadb-restic-plugin/releases/tag/v0.28.0)

- [9f2e49b5](https://github.com/kubedb/mariadb-restic-plugin/commit/9f2e49b5) Prepare for release v0.28.0 (#108)



## [kubedb/memcached](https://github.com/kubedb/memcached)

### [v0.64.0](https://github.com/kubedb/memcached/releases/tag/v0.64.0)

- [e95e1cb9](https://github.com/kubedb/memcached/commit/e95e1cb99) Prepare for release v0.64.0 (#563)



## [kubedb/migrator](https://github.com/kubedb/migrator)

### [v0.10.0](https://github.com/kubedb/migrator/releases/tag/v0.10.0)

- [6831b06a](https://github.com/kubedb/migrator/commit/6831b06a) Prepare for release v0.10.0 (#62)



## [kubedb/milvus](https://github.com/kubedb/milvus)

### [v0.11.0](https://github.com/kubedb/milvus/releases/tag/v0.11.0)

- [3ba1c117](https://github.com/kubedb/milvus/commit/3ba1c117) Prepare for release v0.11.0 (#94)
- [8b6dc017](https://github.com/kubedb/milvus/commit/8b6dc017) Add DC-DR for Milvus (#91)
- [fb416e08](https://github.com/kubedb/milvus/commit/fb416e08) Surface a missing Etcd CRD for internal meta storage as an event and condition (#92)



## [kubedb/milvus-archiver](https://github.com/kubedb/milvus-archiver)

### [v0.4.0](https://github.com/kubedb/milvus-archiver/releases/tag/v0.4.0)

- [1cecd9b](https://github.com/kubedb/milvus-archiver/commit/1cecd9b) Prepare for release v0.4.0 (#11)



## [kubedb/milvus-backup-plugin](https://github.com/kubedb/milvus-backup-plugin)

### [v0.3.0](https://github.com/kubedb/milvus-backup-plugin/releases/tag/v0.3.0)

- [3c62c70](https://github.com/kubedb/milvus-backup-plugin/commit/3c62c70) Prepare for release v0.3.0 (#10)



## [kubedb/milvus-csi-snapshotter-plugin](https://github.com/kubedb/milvus-csi-snapshotter-plugin)

### [v0.4.0](https://github.com/kubedb/milvus-csi-snapshotter-plugin/releases/tag/v0.4.0)

- [6fd717a](https://github.com/kubedb/milvus-csi-snapshotter-plugin/commit/6fd717a) Prepare for release v0.4.0 (#6)



## [kubedb/mongodb](https://github.com/kubedb/mongodb)

### [v0.63.0](https://github.com/kubedb/mongodb/releases/tag/v0.63.0)

- [21bf5178](https://github.com/kubedb/mongodb/commit/21bf5178e) Prepare for release v0.63.0 (#797)
- [8cb57116](https://github.com/kubedb/mongodb/commit/8cb571168) Resume health check when a parallel ops task fails (#796)
- [7ed0b372](https://github.com/kubedb/mongodb/commit/7ed0b3729) Fail the ops request when a parallel task hits its timeout (#795)
- [a21d668e](https://github.com/kubedb/mongodb/commit/a21d668e7) Copy restore storage credential Secret into the DB namespace for oplog restore (#794)



## [kubedb/mongodb-csi-snapshotter-plugin](https://github.com/kubedb/mongodb-csi-snapshotter-plugin)

### [v0.31.0](https://github.com/kubedb/mongodb-csi-snapshotter-plugin/releases/tag/v0.31.0)

- [424665a9](https://github.com/kubedb/mongodb-csi-snapshotter-plugin/commit/424665a9) Prepare for release v0.31.0 (#96)



## [kubedb/mongodb-restic-plugin](https://github.com/kubedb/mongodb-restic-plugin)

### [v0.33.0](https://github.com/kubedb/mongodb-restic-plugin/releases/tag/v0.33.0)

- [99147821](https://github.com/kubedb/mongodb-restic-plugin/commit/99147821) Prepare for release v0.33.0 (#143)



## [kubedb/mssql-coordinator](https://github.com/kubedb/mssql-coordinator)

### [v0.25.0](https://github.com/kubedb/mssql-coordinator/releases/tag/v0.25.0)

- [c1eab014](https://github.com/kubedb/mssql-coordinator/commit/c1eab014) Prepare for release v0.25.0 (#89)



## [kubedb/mssqlserver](https://github.com/kubedb/mssqlserver)

### [v0.25.0](https://github.com/kubedb/mssqlserver/releases/tag/v0.25.0)

- [e413fcb4](https://github.com/kubedb/mssqlserver/commit/e413fcb4) Prepare for release v0.25.0 (#167)
- [4402972b](https://github.com/kubedb/mssqlserver/commit/4402972b) Fix MSSQL log-backup archiver using a stale password after rotate-auth (#165)



## [kubedb/mssqlserver-archiver](https://github.com/kubedb/mssqlserver-archiver)

### [v0.24.0](https://github.com/kubedb/mssqlserver-archiver/releases/tag/v0.24.0)

- [18b6d29](https://github.com/kubedb/mssqlserver-archiver/commit/18b6d29) Prepare for release v0.24.0 (#41)



## [kubedb/mssqlserver-walg-plugin](https://github.com/kubedb/mssqlserver-walg-plugin)

### [v0.24.0](https://github.com/kubedb/mssqlserver-walg-plugin/releases/tag/v0.24.0)

- [b0626818](https://github.com/kubedb/mssqlserver-walg-plugin/commit/b0626818) Prepare for release v0.24.0 (#74)



## [kubedb/mysql](https://github.com/kubedb/mysql)

### [v0.63.0](https://github.com/kubedb/mysql/releases/tag/v0.63.0)

- [929a6f03](https://github.com/kubedb/mysql/commit/929a6f035) Prepare for release v0.63.0 (#795)
- [588a0c53](https://github.com/kubedb/mysql/commit/588a0c532) Log retention from policy (#794)
- [01b7923b](https://github.com/kubedb/mysql/commit/01b7923bd) Default archiver full backup job runAsUser from the DB (#793)
- [c11878e3](https://github.com/kubedb/mysql/commit/c11878e33) DC-DR: MySQL across data centers (per-DC PetSets, spoke delivery, DR status) (#792)
- [12a560fb](https://github.com/kubedb/mysql/commit/12a560fb2) Look up PITR snapshots in the repository namespace (#791)
- [1271b6b5](https://github.com/kubedb/mysql/commit/1271b6b53) Fix cross-namespace PITR restore (#790)



## [kubedb/mysql-archiver](https://github.com/kubedb/mysql-archiver)

### [v0.31.0](https://github.com/kubedb/mysql-archiver/releases/tag/v0.31.0)

- [e87ada11](https://github.com/kubedb/mysql-archiver/commit/e87ada11) Prepare for release v0.31.0 (#124)
- [6bbbd1f9](https://github.com/kubedb/mysql-archiver/commit/6bbbd1f9) Use Go 1.27, k8s 1.37 & debian:13 (#122)



## [kubedb/mysql-coordinator](https://github.com/kubedb/mysql-coordinator)

### [v0.48.0](https://github.com/kubedb/mysql-coordinator/releases/tag/v0.48.0)

- [c1ef7459](https://github.com/kubedb/mysql-coordinator/commit/c1ef7459) Prepare for release v0.48.0 (#199)
- [d8874520](https://github.com/kubedb/mysql-coordinator/commit/d8874520) Add DC-DR support (#198)



## [kubedb/mysql-csi-snapshotter-plugin](https://github.com/kubedb/mysql-csi-snapshotter-plugin)

### [v0.31.0](https://github.com/kubedb/mysql-csi-snapshotter-plugin/releases/tag/v0.31.0)

- [6c35c01d](https://github.com/kubedb/mysql-csi-snapshotter-plugin/commit/6c35c01d) Prepare for release v0.31.0 (#93)



## [kubedb/mysql-restic-plugin](https://github.com/kubedb/mysql-restic-plugin)

### [v0.33.0](https://github.com/kubedb/mysql-restic-plugin/releases/tag/v0.33.0)

- [7df4e445](https://github.com/kubedb/mysql-restic-plugin/commit/7df4e445) Prepare for release v0.33.0 (#129)



## [kubedb/mysql-router-init](https://github.com/kubedb/mysql-router-init)

### [v0.48.0](https://github.com/kubedb/mysql-router-init/releases/tag/v0.48.0)

- [a6567cc](https://github.com/kubedb/mysql-router-init/commit/a6567cc) Prepare for release v0.48.0 (#75)



## [kubedb/neo4j](https://github.com/kubedb/neo4j)

### [v0.11.0](https://github.com/kubedb/neo4j/releases/tag/v0.11.0)

- [f2af4dc9](https://github.com/kubedb/neo4j/commit/f2af4dc9) Prepare for release v0.11.0 (#74)



## [kubedb/ops-manager](https://github.com/kubedb/ops-manager)

### [v0.57.0](https://github.com/kubedb/ops-manager/releases/tag/v0.57.0)

- [2496c16b](https://github.com/kubedb/ops-manager/commit/2496c16b9) Prepare for release v0.57.0 (#915)
- [df8a7a23](https://github.com/kubedb/ops-manager/commit/df8a7a230) Use the innoDBCluster MySQL update constraints in recommendations (#914)



## [kubedb/oracle](https://github.com/kubedb/oracle)

### [v0.16.0](https://github.com/kubedb/oracle/releases/tag/v0.16.0)

- [c5b02820](https://github.com/kubedb/oracle/commit/c5b02820) Prepare for release v0.16.0 (#94)
- [8b55e1eb](https://github.com/kubedb/oracle/commit/8b55e1eb) Add branched mode for KubeDB Courier Branch (#67)



## [kubedb/oracle-backup-plugin](https://github.com/kubedb/oracle-backup-plugin)

### [v0.4.0](https://github.com/kubedb/oracle-backup-plugin/releases/tag/v0.4.0)

- [4021a1f](https://github.com/kubedb/oracle-backup-plugin/commit/4021a1f) Prepare for release v0.4.0 (#14)



## [kubedb/oracle-coordinator](https://github.com/kubedb/oracle-coordinator)

### [v0.16.0](https://github.com/kubedb/oracle-coordinator/releases/tag/v0.16.0)

- [ce85e0fe](https://github.com/kubedb/oracle-coordinator/commit/ce85e0fe) Prepare for release v0.16.0 (#52)
- [f9d0894a](https://github.com/kubedb/oracle-coordinator/commit/f9d0894a) Re-bootstrap Data Guard on a volume cloned from another petset (#51)



## [kubedb/percona-xtradb](https://github.com/kubedb/percona-xtradb)

### [v0.57.0](https://github.com/kubedb/percona-xtradb/releases/tag/v0.57.0)

- [69638361](https://github.com/kubedb/percona-xtradb/commit/696383613) Prepare for release v0.57.0 (#482)



## [kubedb/percona-xtradb-coordinator](https://github.com/kubedb/percona-xtradb-coordinator)

### [v0.43.0](https://github.com/kubedb/percona-xtradb-coordinator/releases/tag/v0.43.0)

- [0310d5cd](https://github.com/kubedb/percona-xtradb-coordinator/commit/0310d5cd) Prepare for release v0.43.0 (#142)



## [kubedb/pg-coordinator](https://github.com/kubedb/pg-coordinator)

### [v0.54.0](https://github.com/kubedb/pg-coordinator/releases/tag/v0.54.0)

- [a5c7765d](https://github.com/kubedb/pg-coordinator/commit/a5c7765d) Prepare for release v0.54.0 (#300)
- [65cf4f01](https://github.com/kubedb/pg-coordinator/commit/65cf4f01) Postgres DC-DR: all coordinator changes in one branch (#299)



## [kubedb/pgbouncer](https://github.com/kubedb/pgbouncer)

### [v0.57.0](https://github.com/kubedb/pgbouncer/releases/tag/v0.57.0)

- [c7a30710](https://github.com/kubedb/pgbouncer/commit/c7a307106) Prepare for release v0.57.0 (#437)



## [kubedb/pgpool](https://github.com/kubedb/pgpool)

### [v0.25.0](https://github.com/kubedb/pgpool/releases/tag/v0.25.0)

- [feb9d9cd](https://github.com/kubedb/pgpool/commit/feb9d9cd) Prepare for release v0.25.0 (#158)



## [kubedb/postgres](https://github.com/kubedb/postgres)

### [v0.70.0](https://github.com/kubedb/postgres/releases/tag/v0.70.0)

- [bbf56a0e](https://github.com/kubedb/postgres/commit/bbf56a0e6) Prepare for release v0.70.0 (#975)
- [b89b7a7c](https://github.com/kubedb/postgres/commit/b89b7a7c7) Enable the exporter stat_checkpointer collector for PostgreSQL 17+ (#971)
- [a0d3727d](https://github.com/kubedb/postgres/commit/a0d3727de) Postgres DC-DR: all ops, monitoring and backup changes in one branch (#970)
- [b86f6cca](https://github.com/kubedb/postgres/commit/b86f6cca8) Derive log retention period from the archiver's RetentionPolicy (#974)
- [e3bd068c](https://github.com/kubedb/postgres/commit/e3bd068cb) Set repository namespace in PITR RestoreSession data source (#969)



## [kubedb/postgres-archiver](https://github.com/kubedb/postgres-archiver)

### [v0.31.0](https://github.com/kubedb/postgres-archiver/releases/tag/v0.31.0)

- [b793074a](https://github.com/kubedb/postgres-archiver/commit/b793074a) Prepare for release v0.31.0 (#133)
- [330e1223](https://github.com/kubedb/postgres-archiver/commit/330e1223) Use Go 1.27, k8s 1.37 & debian:13 (#132)
- [d8af85ee](https://github.com/kubedb/postgres-archiver/commit/d8af85ee) Postgres DC-DR: WAL archiving changes on current master (#129)
- [316e1c8c](https://github.com/kubedb/postgres-archiver/commit/316e1c8c) Add Postgres 19 (#130)



## [kubedb/postgres-restic-plugin](https://github.com/kubedb/postgres-restic-plugin)

### [v0.33.0](https://github.com/kubedb/postgres-restic-plugin/releases/tag/v0.33.0)

- [69f7c816](https://github.com/kubedb/postgres-restic-plugin/commit/69f7c816) Prepare for release v0.33.0 (#140)
- [17b700c0](https://github.com/kubedb/postgres-restic-plugin/commit/17b700c0) Use Go 1.27, k8s 1.37 & debian:13 (#139)
- [3dcf47cf](https://github.com/kubedb/postgres-restic-plugin/commit/3dcf47cf) Postgres DC-DR: logical and physical backup changes in one branch (#137)
- [982b0f9e](https://github.com/kubedb/postgres-restic-plugin/commit/982b0f9e) Add Postgres 19 (#138)



## [kubedb/provider-aws](https://github.com/kubedb/provider-aws)

### [v0.31.0](https://github.com/kubedb/provider-aws/releases/tag/v0.31.0)




## [kubedb/provider-azure](https://github.com/kubedb/provider-azure)

### [v0.31.0](https://github.com/kubedb/provider-azure/releases/tag/v0.31.0)




## [kubedb/provider-gcp](https://github.com/kubedb/provider-gcp)

### [v0.31.0](https://github.com/kubedb/provider-gcp/releases/tag/v0.31.0)




## [kubedb/provisioner](https://github.com/kubedb/provisioner)

### [v0.70.0](https://github.com/kubedb/provisioner/releases/tag/v0.70.0)

- [0b92c243](https://github.com/kubedb/provisioner/commit/0b92c2435) Prepare for release v0.70.0 (#250)



## [kubedb/proxysql](https://github.com/kubedb/proxysql)

### [v0.57.0](https://github.com/kubedb/proxysql/releases/tag/v0.57.0)

- [d4f5e35f](https://github.com/kubedb/proxysql/commit/d4f5e35f8) Prepare for release v0.57.0 (#459)



## [kubedb/qdrant-csi-snapshotter-plugin](https://github.com/kubedb/qdrant-csi-snapshotter-plugin)

### [v0.2.0](https://github.com/kubedb/qdrant-csi-snapshotter-plugin/releases/tag/v0.2.0)

- [ae0059a](https://github.com/kubedb/qdrant-csi-snapshotter-plugin/commit/ae0059a) Prepare for release v0.2.0 (#5)
- [502c20b](https://github.com/kubedb/qdrant-csi-snapshotter-plugin/commit/502c20b) Snapshot Backup Qdrant With Kubestash (#1)
- [4b27858](https://github.com/kubedb/qdrant-csi-snapshotter-plugin/commit/4b27858) Use Go 1.27, k8s 1.37 & debian:13 (#4)
- [709ab7b](https://github.com/kubedb/qdrant-csi-snapshotter-plugin/commit/709ab7b) Configure dependabot refresh schedule (#3)
- [0a68a59](https://github.com/kubedb/qdrant-csi-snapshotter-plugin/commit/0a68a59) Configure dependabot refresh schedule (#2)



## [kubedb/qdrant-restic-plugin](https://github.com/kubedb/qdrant-restic-plugin)

### [v0.6.0](https://github.com/kubedb/qdrant-restic-plugin/releases/tag/v0.6.0)

- [675e230](https://github.com/kubedb/qdrant-restic-plugin/commit/675e230) Prepare for release v0.6.0 (#17)



## [kubedb/rabbitmq](https://github.com/kubedb/rabbitmq)

### [v0.25.0](https://github.com/kubedb/rabbitmq/releases/tag/v0.25.0)

- [b54d509b](https://github.com/kubedb/rabbitmq/commit/b54d509b) Prepare for release v0.25.0 (#162)
- [8e207181](https://github.com/kubedb/rabbitmq/commit/8e207181) Add CI-gated RabbitMQ DC-DR operator substrate (#143)



## [kubedb/rabbitmq-coordinator](https://github.com/kubedb/rabbitmq-coordinator)

### [v0.2.0](https://github.com/kubedb/rabbitmq-coordinator/releases/tag/v0.2.0)

- [3d33896](https://github.com/kubedb/rabbitmq-coordinator/commit/3d33896) Prepare for release v0.2.0 (#4)



## [kubedb/redis](https://github.com/kubedb/redis)

### [v0.63.0](https://github.com/kubedb/redis/releases/tag/v0.63.0)

- [c5fa7253](https://github.com/kubedb/redis/commit/c5fa72539) Prepare for release v0.63.0 (#688)
- [d625d69a](https://github.com/kubedb/redis/commit/d625d69a2) Add DC-DR (#687)



## [kubedb/redis-coordinator](https://github.com/kubedb/redis-coordinator)

### [v0.49.0](https://github.com/kubedb/redis-coordinator/releases/tag/v0.49.0)

- [cccec857](https://github.com/kubedb/redis-coordinator/commit/cccec857) Prepare for release v0.49.0 (#175)
- [07b20f01](https://github.com/kubedb/redis-coordinator/commit/07b20f01) Add DC-DR (#174)



## [kubedb/redis-restic-plugin](https://github.com/kubedb/redis-restic-plugin)

### [v0.33.0](https://github.com/kubedb/redis-restic-plugin/releases/tag/v0.33.0)

- [11858e57](https://github.com/kubedb/redis-restic-plugin/commit/11858e57) Prepare for release v0.33.0 (#122)



## [kubedb/replication-mode-detector](https://github.com/kubedb/replication-mode-detector)

### [v0.57.0](https://github.com/kubedb/replication-mode-detector/releases/tag/v0.57.0)

- [bcf4af07](https://github.com/kubedb/replication-mode-detector/commit/bcf4af07) Prepare for release v0.57.0 (#336)



## [kubedb/schema-manager](https://github.com/kubedb/schema-manager)

### [v0.46.0](https://github.com/kubedb/schema-manager/releases/tag/v0.46.0)

- [f75b5fcc](https://github.com/kubedb/schema-manager/commit/f75b5fcc) Prepare for release v0.46.0 (#182)



## [kubedb/singlestore](https://github.com/kubedb/singlestore)

### [v0.25.0](https://github.com/kubedb/singlestore/releases/tag/v0.25.0)

- [a31784c8](https://github.com/kubedb/singlestore/commit/a31784c8) Prepare for release v0.25.0 (#152)



## [kubedb/singlestore-coordinator](https://github.com/kubedb/singlestore-coordinator)

### [v0.25.0](https://github.com/kubedb/singlestore-coordinator/releases/tag/v0.25.0)

- [fdb07294](https://github.com/kubedb/singlestore-coordinator/commit/fdb07294) Prepare for release v0.25.0 (#86)



## [kubedb/singlestore-restic-plugin](https://github.com/kubedb/singlestore-restic-plugin)

### [v0.28.0](https://github.com/kubedb/singlestore-restic-plugin/releases/tag/v0.28.0)

- [c72cb382](https://github.com/kubedb/singlestore-restic-plugin/commit/c72cb382) Prepare for release v0.28.0 (#101)



## [kubedb/solr-backup-plugin](https://github.com/kubedb/solr-backup-plugin)

### [v0.4.0](https://github.com/kubedb/solr-backup-plugin/releases/tag/v0.4.0)

- [44daa1f9](https://github.com/kubedb/solr-backup-plugin/commit/44daa1f9) Replace hub command with gh command in script (#28)
- [ec03eb9c](https://github.com/kubedb/solr-backup-plugin/commit/ec03eb9c) Prepare for release v0.4.0 (#27)



## [kubedb/tests](https://github.com/kubedb/tests)

### [v0.55.0](https://github.com/kubedb/tests/releases/tag/v0.55.0)

- [4e732f5a](https://github.com/kubedb/tests/commit/4e732f5ac) Prepare for release v0.55.0 (#564)



## [kubedb/ui-server](https://github.com/kubedb/ui-server)

### [v0.46.0](https://github.com/kubedb/ui-server/releases/tag/v0.46.0)

- [572012f9](https://github.com/kubedb/ui-server/commit/572012f90) Prepare for release v0.46.0 (#234)



## [kubedb/weaviate](https://github.com/kubedb/weaviate)

### [v0.11.0](https://github.com/kubedb/weaviate/releases/tag/v0.11.0)

- [49657ec6](https://github.com/kubedb/weaviate/commit/49657ec6) Prepare for release v0.11.0 (#67)



## [kubedb/webhook-server](https://github.com/kubedb/webhook-server)

### [v0.46.0](https://github.com/kubedb/webhook-server/releases/tag/v0.46.0)

- [c2bfb614](https://github.com/kubedb/webhook-server/commit/c2bfb614d) Prepare for release v0.46.0 (#251)



## [kubedb/xtrabackup-restic-plugin](https://github.com/kubedb/xtrabackup-restic-plugin)

### [v0.18.0](https://github.com/kubedb/xtrabackup-restic-plugin/releases/tag/v0.18.0)

- [bb500087](https://github.com/kubedb/xtrabackup-restic-plugin/commit/bb500087) Prepare for release v0.18.0 (#70)



## [kubedb/zookeeper](https://github.com/kubedb/zookeeper)

### [v0.25.0](https://github.com/kubedb/zookeeper/releases/tag/v0.25.0)

- [69c5dd85](https://github.com/kubedb/zookeeper/commit/69c5dd85) Prepare for release v0.25.0 (#147)



## [kubedb/zookeeper-restic-plugin](https://github.com/kubedb/zookeeper-restic-plugin)

### [v0.25.0](https://github.com/kubedb/zookeeper-restic-plugin/releases/tag/v0.25.0)

- [b3cd1cb0](https://github.com/kubedb/zookeeper-restic-plugin/commit/b3cd1cb0) Prepare for release v0.25.0 (#85)




