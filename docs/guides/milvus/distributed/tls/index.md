---
title: TLS on a DC-DR Milvus
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-tls
    name: TLS
    parent: milvus-distributed
    weight: 55
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# TLS on a DC-DR Milvus

A DC-DR Milvus can use TLS for its clients and for its replication. You choose it when you create the database: it cannot be turned on, turned off or changed to another issuer later.

## Before You Begin

- Install [cert-manager](https://cert-manager.io/docs/installation/) on the hub. The data centers do not need it: KubeDB sends them the certificates.
- Create an `Issuer` in the namespace of the database, or a `ClusterIssuer`, as in [Milvus TLS](/docs/guides/milvus/tls/). Both data centers use certificates of this one issuer, so they trust each other.

## Create the database with TLS

Add `spec.tls` to the YAML of [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md):

```yaml
spec:
  tls:
    issuerRef:
      apiGroup: cert-manager.io
      kind: Issuer
      name: milvus-issuer
    external:
      mode: TLS
    internal:
      mode: TLS
```

- `external` is for the clients, for the replication between the data centers, and for the rebuild of a data center.
- `internal` is for the traffic between the Milvus pods of one data center.

> **Note:** `external.mode: mTLS` is refused on a DC-DR Milvus. Milvus would then ask for a client certificate on its REST port too, which the rebuild of a data center cannot send, so an old primary could not come back as a standby after a failover.

The server certificate is valid for the slice names, so clients can check it on `milvus-dcdr.demo.svc.slice.local`, before and after a failover.

## Rotate the certificates

cert-manager renews a certificate before it expires. A Milvus pod reads its certificates when it starts, so run a [ReconfigureTLS](/docs/guides/milvus/distributed/day-2-operations/index.md#reconfiguretls) request with `rotateCertificates: true` to renew them and restart the pods in a safe order.

## Next Steps

- [Day-2 operations](/docs/guides/milvus/distributed/day-2-operations/index.md).
