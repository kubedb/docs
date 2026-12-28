---
title: Monitoring a DC-DR Milvus
menu:
  docs_{{ .version }}:
    identifier: milvus-distributed-monitoring
    name: Monitoring
    parent: milvus-distributed
    weight: 70
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Monitoring a DC-DR Milvus

One Prometheus on the hub scrapes the Milvus and CDC pods of both data centers.

## Before You Begin

- The hub must be part of the KubeSlice slice, and **the Prometheus pod must be on the slice**. Otherwise it cannot reach the pods of the data centers.
- Install the [Prometheus operator](https://github.com/prometheus-operator/prometheus-operator) on the hub. See [Monitoring Milvus](/docs/guides/milvus/monitoring/overview.md).

## Turn it on

Add `spec.monitor` to the `Milvus`, when you create it or later. No pod restarts.

```yaml
spec:
  monitor:
    agent: prometheus.io/operator
    prometheus:
      serviceMonitor:
        labels:
          release: prometheus
        interval: 10s
```

KubeDB creates the Service `milvus-dcdr-stats` with the addresses of the pods of both data centers, and a ServiceMonitor for it. The name of a pod shows its data center: `milvus-dcdr-spoke-1-...`.

- The addresses are refreshed every minute, so a restarted pod can be missing for about a minute. While an ops request runs they are not refreshed.
- The pods of a data center that cannot be reached stay in the list, and Prometheus shows them as down (`up == 0`).
- The metrics port `9091` is plain HTTP, also with `spec.tls`.

## Replication metrics

Only the CDC pod of the active data center reports them.

| What | Query |
|---|---|
| Streams that are not connected | `milvus_cdc_stream_rpc_connections{connection_status="disconnected"}` |
| Lag in seconds, per channel | `max by (channel_name) (milvus_wal_last_confirmed_time_tick) - on(channel_name) group_right() max by (channel_name, target_channel_name) (milvus_cdc_last_replicated_time_tick)` |
| Latency in milliseconds | `milvus_cdc_replicate_end_to_end_latency` |

> **Note:** The lag stays 0 while nothing is written, even when the standby is away. Always watch the streams too.

## Alerts

The `milvus-alerts` chart has three replication alerts for a DC-DR Milvus. They are off by default; turn them on with `--set form.alert.groups.dcdr.enabled=warning`:

| Alert | Fires when, for 5 minutes |
|---|---|
| `MilvusReplicationDisconnected` | the CDC of the active data center has streams that are not connected to the standby |
| `MilvusReplicationLagHigh` | the standby is more than 30 seconds behind; set `form.alert.groups.dcdr.rules.milvusReplicationLagHigh.val` to your `maxFailoverLagSeconds` |
| `MilvusReplicationMetricsMissing` | no CDC pod reports replication, so the other two cannot fire |

Prometheus sets no `pod` label on the metrics of a DC-DR Milvus. In your own rules, select the database with `job="<name>-stats"`, for example `job="milvus-dcdr-stats"`.

## Next Steps

- [Switchover and failover](/docs/guides/milvus/distributed/switchover-failover/index.md).
