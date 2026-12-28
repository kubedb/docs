---
title: Tear Down a DC-DR Milvus
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-teardown
    name: Teardown
    parent: milvus-distributed
    weight: 80
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Tear Down a DC-DR Milvus

This page deletes a DC-DR Milvus, cleans its meta etcds and object storage so that they can be used again, and removes its failover group. To remove the hub add-ons and the clusters, see [Tear down a DC-DR installation](/docs/guides/postgres/distributed/teardown/index.md#remove-the-hub-add-ons-and-keep-the-clusters).

## Before You Begin

- This page assumes the database `milvus-dcdr` in the namespace `demo`, created as in [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md).
- Stop the applications that use the database, and take a backup of any data you want to keep.

```bash
export HUB=~/dcdr/hub.kubeconfig S1=~/dcdr/spoke-1.kubeconfig S2=~/dcdr/spoke-2.kubeconfig
```

## Delete the Milvus

What happens to the data depends on `spec.deletionPolicy`:

- `DoNotTerminate` blocks the deletion;
- `Halt` keeps the PVCs and the Secrets;
- `Delete` removes the PVCs and keeps the Secrets;
- `WipeOut` removes everything KubeDB created, the Secrets included.

No policy deletes the data in the meta etcds or the object storage: they are not created by KubeDB.

```bash
$ kubectl --kubeconfig $HUB -n demo delete milvus milvus-dcdr
milvus.kubedb.com "milvus-dcdr" deleted
```

With `WipeOut`, the ManifestWorks, the per data center PlacementPolicies (`milvus-dcdr-spoke-1`, `milvus-dcdr-spoke-2`), the PetSets, pods, PVCs, Services and ServiceExports on both spokes are gone within about a minute. Check:

```bash
$ kubectl --kubeconfig $HUB -n demo get petset | grep milvus-dcdr
$ for dc in spoke-1 spoke-2; do kubectl --kubeconfig $HUB -n $dc get manifestwork | grep milvus-dcdr; done
$ kubectl --kubeconfig $HUB get placementpolicy | grep milvus-dcdr-
$ for k in $S1 $S2; do kubectl --kubeconfig $k -n demo get pods,pvc,svc,serviceexport -l app.kubernetes.io/instance=milvus-dcdr; done
```

Every command must print nothing.

The Lease `primary-dc-<failover group>` in the namespace `dc-failover` of the hub, and the ConfigMap of the same name on the spokes, belong to the DR control plane, not to the Milvus. They stay after the Milvus is deleted.

## Clean the meta etcds and the object storage

A new Milvus must start on an empty etcd and an empty object storage path; otherwise it starts on the old metadata, or KubeDB refuses the used path. To use them again, delete the old data.

Meta etcd, in each data center:

```bash
$ kubectl --kubeconfig $S1 -n demo exec milvus-dcdr-etcd-spoke-1-0 -c etcd -- etcdctl del --prefix ''
$ kubectl --kubeconfig $S2 -n demo exec milvus-dcdr-etcd-spoke-2-0 -c etcd -- etcdctl del --prefix ''
```

Object storage: delete the data under the root path with your object storage's tools, for example with the MinIO client `mc`:

```bash
# shared object storage: both data centers are under <rootPath>/
$ mc rm --recursive --force <alias>/milvus-dcdr/shared/
# dedicated object storage: each data center's bucket and root path
$ mc rm --recursive --force <alias>/milvus-dcdr-spoke-1/milvus/
$ mc rm --recursive --force <alias>/milvus-dcdr-spoke-2/milvus/
```

Or, to keep nothing at all, delete the etcds and the secrets:

```bash
$ kubectl --kubeconfig $S1 -n demo delete -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/meta-etcd-spoke-1.yaml
$ kubectl --kubeconfig $S2 -n demo delete -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/meta-etcd-spoke-2.yaml
$ for k in $S1 $S2; do kubectl --kubeconfig $k -n demo delete pvc -l 'app in (milvus-dcdr-etcd-spoke-1,milvus-dcdr-etcd-spoke-2)'; done
$ kubectl --kubeconfig $HUB -n demo delete secret milvus-dcdr-objstore milvus-dcdr-objstore-spoke-1 milvus-dcdr-objstore-spoke-2 --ignore-not-found
```

## Remove the client and the failover group

```bash
$ kubectl --kubeconfig $S1 -n demo delete -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/distributed/provision/yamls/milvus-client.yaml
$ kubectl --kubeconfig $HUB delete placementpolicy milvus-dcdr
$ kubectl --kubeconfig $HUB delete failovergroup milvus-dcdr
```

Delete the PlacementPolicy only after the Milvus is gone. The group's Lease `primary-dc-milvus-dcdr` and its marker ConfigMaps stay; remove them as in [Remove the group's Lease and markers](/docs/guides/postgres/distributed/teardown/index.md#remove-the-groups-lease-and-markers), or keep them to create a Milvus in the same group again.

## Next Steps

- Start again from [Provision a DC-DR Milvus](/docs/guides/milvus/distributed/provision/index.md).
