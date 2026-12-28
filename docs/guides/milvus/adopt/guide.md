---
title: Adopt an Existing Milvus Cluster
menu:
  docs_{{ .version }}:
    identifier: milvus-adopt-guide
    name: Guide
    parent: milvus-adopt
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeDB? Please start [here](/docs/README.md).

# Adopt an Existing Milvus Cluster

This guide moves a Distributed Milvus that already runs in Kubernetes (for example, installed with a Helm chart) under KubeDB management **in place**, while it keeps serving.

What stays the same:

- **The data.** Metadata stays in the same etcd, and segments, indexes and the write-ahead log stay in the same bucket. Nothing is copied.
- **The client address.** The Service clients connect to keeps its name, IP, ports and type (`ClusterIP`, `NodePort` or `LoadBalancer`).
- **The credentials and TLS.** The root user, the etcd and object storage credentials and the certificates do not change.

What changes: the pods. The chart's Deployments and StatefulSets are replaced, one pod at a time, by KubeDB PetSets that run the same Milvus version against the same data.

One command, `kubectl dba adopt milvus`, does the whole thing. You run it three times: `plan` to check, `run` to adopt, and `rollback` only if you want to undo. You do not need to write any KubeDB YAML.

> On a test copy of a production setup (5 roles, 15 pods, etcd with mTLS and authentication, proxy TLS, HPA, NetworkPolicies), the adoption took about 20 minutes. A client sending searches and inserts the whole time saw no failed request, and no acknowledged insert was lost. Rolling back took about half an hour, also with no failed request.

## How it works

1. `plan` reads the running cluster (workloads, `milvus.yaml`, Services, Secrets, NetworkPolicies, autoscalers) and checks everything the adoption depends on. It changes nothing.
2. `run` creates a Milvus object with every role at 0 replicas, so nothing runs yet. It then checks that KubeDB would read the data from exactly where the running cluster reads it.
3. Then it moves the roles in the order Proxy, MixCoord, DataNode, StreamingNode, QueryNode. For each pod it starts one KubeDB pod, waits until it is Ready, and only then stops one chart pod. Both kinds of pod serve side by side while this happens.
4. It records every step in a ConfigMap. If the command stops for any reason, run it again and it continues from where it stopped.

## Before You Begin

Go through this list once. Every item has a command to check it.

| # | Check | How |
|---|---|---|
| 1 | KubeDB is installed, and it is a release that supports adoption | `kubectl get pods -n kubedb` shows the provisioner running. See [Setup](/docs/setup/README.md) |
| 2 | The `kubectl dba` plugin is installed on **your machine** (installing KubeDB in the cluster does not install it) | `kubectl dba version`. See [Setup](/docs/setup/README.md) |
| 3 | Your kubeconfig can read and change Deployments, Services, Secrets, ConfigMaps, NetworkPolicies and HorizontalPodAutoscalers in the Milvus namespace | `for r in deployments services secrets configmaps networkpolicies horizontalpodautoscalers; do kubectl auth can-i '*' $r -n milvus; done` prints `yes` six times |
| 4 | It is a **Distributed** Milvus **2.6** | `kubectl get deploy,sts -n milvus` shows separate proxy, mixcoord, datanode, querynode and streamingnode workloads, and the image tag is `v2.6.x` |
| 5 | KubeDB has a `MilvusVersion` for that exact image (with the `-gpu` suffix for a GPU image) | `kubectl get milvusversions`. `plan` checks this too |
| 6 | The write-ahead log is **Woodpecker** on object storage | `kubectl logs -n milvus deploy/<streamingnode> \| grep -m1 walName` prints `walName=woodpecker`. A cluster on Pulsar or Kafka cannot be adopted |
| 7 | The etcd is used only by this Milvus | KubeDB connects to it and never changes it |
| 8 | There is room for **one extra pod** of each role, at most one at a time (the largest is a QueryNode, with its GPU if it uses one) | `kubectl describe nodes` (Allocated resources). Without the room, use `--method stop-start`, which has short pauses instead |
| 9 | You have a backup that you have restored at least once | See [Backup and Restore](/docs/guides/milvus/backup/logical/guide.md) |

> **Rehearse first.** Run the whole procedure once on a copy of the setup with test data: same chart, same values, same etcd and object storage settings. Note how long one QueryNode takes to load its collections. That is most of the handover time, and it is the value you give `--querynode-delay`.

The examples use the Helm release `my-release` in the namespace `milvus`. Replace both with your own.

## Step 1: Find the release name

The release name is the value of the `app.kubernetes.io/instance` label on the Milvus workloads. For a Helm install, it is usually the Helm release name:

```bash
$ helm list -n milvus
NAME        NAMESPACE  REVISION  STATUS    CHART          APP VERSION
my-release  milvus     3         deployed  milvus-4.2.0   2.6.15

$ kubectl get deploy -n milvus -L app.kubernetes.io/instance,app.kubernetes.io/component
NAME                              READY   INSTANCE     COMPONENT
my-release-milvus-proxy           3/3     my-release   proxy
my-release-milvus-mixcoord        2/2     my-release   mixcoord
my-release-milvus-datanode        2/2     my-release   datanode
my-release-milvus-querynode       6/6     my-release   querynode
my-release-milvus-streamingnode   2/2     my-release   streamingnode
```

The command finds each workload's role from the `component` label, or from `app.kubernetes.io/component` if `component` is missing. If your chart uses other labels, see [If plan finds no workloads](#fix-what-plan-reports).

## Step 2: Check with `plan`

```bash
$ kubectl dba adopt milvus plan my-release -n milvus --output-dir ./adopt
```

`plan` only reads; it is always safe to run. It prints one line per check:

```
Pre-flight checks for my-release in namespace milvus:
  [OK   ] proxy         Deployment my-release-milvus-proxy, 3 replicas
  [OK   ] mixcoord      Deployment my-release-milvus-mixcoord, 2 replicas
  [OK   ] datanode      Deployment my-release-milvus-datanode, 2 replicas
  [OK   ] querynode     Deployment my-release-milvus-querynode, 6 replicas
  [OK   ] streamingnode Deployment my-release-milvus-streamingnode, 2 replicas
  [OK   ] config read from ConfigMap my-release-milvus key milvus.yaml
  [OK   ] client Service my-release-milvus (10.43.204.69) is taken over: same name, IP and ports
  [OK   ] write-ahead log: woodpecker
  [OK   ] etcd https://my-etcd-0.my-etcd:2379,..., root path "by-dev" (kept)
  [OK   ] etcd endpoint https://my-etcd-0.my-etcd:2379 resolves only inside namespace milvus; the Milvus gets https://my-etcd-0.my-etcd.milvus.svc:2379
  [OK   ] etcd root user taken from the proxy's environment (ETCD_AUTH_USERNAME, ETCD_AUTH_PASSWORD); run creates Secret my-release-milvus-etcd-auth
  [OK   ] object storage keys taken from the proxy's environment (MINIO_ACCESS_KEY_ID, MINIO_SECRET_ACCESS_KEY)
  [OK   ] object storage s3.example.com, bucket milvus-data, root path "files" (kept)
  [OK   ] image milvusdb/milvus:v2.6.15 -> MilvusVersion 2.6.15
  [OK   ] etcd TLS: Secret my-etcd-client-tls is used as it is
  [OK   ] NetworkPolicy milvus/my-etcd allows the chart's pods by label; run creates NetworkPolicy milvus/my-etcd-my-release-milvus that gives KubeDB's pods the same access
  [WARN ] HorizontalPodAutoscaler my-release-milvus-proxy scales Deployment my-release-milvus-proxy (3-10 replicas); it would start the chart's pods again, so run deletes it before any pod moves and rollback recreates it
  [WARN ] Deployment my-release-milvus-proxy sets MILVUS_CONFIG_FILE, which the KubeDB operator sets itself; it is not carried over

Wrote 00-networkpolicies.yaml, 00-secrets.yaml, 01-adopt-state.yaml, 02-milvus.yaml, adopt.yaml to ./adopt

Handover (overlap), in this order:
  proxy                    3 replicas: one pod at a time: start one of KubeDB's, wait Ready, stop one of the chart's
  ...
  querynode                6 replicas: one QueryNode at a time: start one, let it serve, stop one

Next: kubectl dba adopt milvus run -f adopt/adopt.yaml --yes
```

How to read it:

- `OK` means nothing to do.
- `WARN` means read the line and make sure it is what you want. Most warnings only say what the command will do for you.
- `ERROR` blocks the adoption. Fix it using the table below, then run `plan` again. Repeat until there is no `ERROR`.

`./adopt` now holds what `run` will create, so you can review it. `adopt/adopt.yaml` holds every option `plan` found or you gave. From now on, pass that file with `-f` instead of repeating flags. It contains Secrets in plain text (mode 0600), so keep the directory private.

### Fix what plan reports

| `plan` says | What it means | What to do |
|---|---|---|
| `ERROR` no workload found for the querynode role (or `found no workloads`) | Your workloads do not carry `app.kubernetes.io/instance=my-release`, or the role is in another label | Give the label: `--role-label my-role-label`, or the selector: `--selector app=milvus`. Or name every workload: `--workload proxy=Deployment/milvus-proxy --workload querynode=Deployment/milvus-qn ...` |
| `ERROR` authentication is on and the config has no defaultRootPassword | Milvus runs with authentication, and `plan` cannot tell the root password from the config | Create a Secret with the current root password and pass it, as in the next row |
| `ERROR` root credentials from ... are rejected by the running cluster | The root password was changed after the first start. Milvus applies `defaultRootPassword` from the config only once | Create a Secret with the current password and pass it: `kubectl create secret generic milvus-root -n milvus --type=kubernetes.io/basic-auth --from-literal=username=root --from-literal=password='<current password>'`, then `--auth-secret milvus-root` |
| `WARN` root credentials from ... could not be checked | `plan` could not log in (common with TLS). Nothing is wrong yet | Make sure the password in `--auth-secret` is the current one, for example by logging in with your usual client |
| `ERROR` write-ahead log is pulsar (or kafka); KubeDB runs Woodpecker only | The cluster uses Pulsar or Kafka | Adoption is not possible. Moving to Woodpecker is a migration |
| `no MilvusVersion for milvusdb/milvus:...` | KubeDB does not know this image | Install the KubeDB catalog that has it (`kubectl get milvusversions` lists what you have), or give `--version` for an image that is the same build under another tag or digest |
| `ERROR` the etcd uses authentication; give its root user ... with --etcd-auth-secret | The etcd user was found neither in `milvus.yaml` nor in the `ETCD_AUTH_USERNAME`/`ETCD_AUTH_PASSWORD` environment variables | Create a basic-auth Secret with the etcd user and password, then `--etcd-auth-secret <secret>` |
| `ERROR` client TLS: the config names no CA (server-only TLS) and none was found ... | The proxy serves TLS (`tlsMode: 1`), and `plan` cannot find the CA that signed its certificate: no `tls.caPemPath`, and no `ca.crt` in the certificate's Secret | Save the CA your clients trust to a file and pass `--tls-server-ca-file ./ca.crt`. It is written to `adopt.yaml` as `tls.serverCAFile`; the path is relative to where you run the command |
| `ERROR` client mTLS is on, so KubeDB needs a client certificate ... | Clients must present a certificate (`tlsMode: 2`) | `--tls-client-secret <secret with tls.crt, tls.key, ca.crt>`. See [Keep the TLS of the cluster](#keep-the-tls-of-the-cluster) |
| `ERROR` ...: the certificate does not cover ..., which KubeDB connects to | KubeDB connects to the client Service by its name, and the certificate lacks one of its forms | Add the names to the certificate, or let KubeDB issue certificates (`--tls-ca-secret` / `--tls-issuer`) |
| `ERROR` Deployment ... runs 0 replicas: nothing to hand over | That workload is stopped, or it has already been adopted | Run `kubectl dba adopt milvus status my-release -n milvus` |
| `OK` ... etcd endpoint ... resolves only inside namespace ... | Your config uses short etcd names (`my-etcd-0.my-etcd`). The KubeDB operator runs in another namespace, so the Milvus gets the full names | If etcd uses TLS, its server certificate must cover the full name (`*.my-etcd.milvus.svc`). Check it as shown below |
| `WARN` HorizontalPodAutoscaler ... | An HPA scales a chart workload, and would start the chart's pods again during the handover | Nothing to do. `run` deletes it before any pod moves, and `rollback` recreates it. KubeDB keeps today's replica count; to autoscale afterwards, see [Autoscaling](/docs/guides/milvus/autoscaler/compute/guide.md) |
| `ERROR` Deployment ...: environment variable ...: ..., so the new pods would not start | A chart environment variable points at a missing Secret or key; the new pods would not start | Create it, or remove the variable from the chart workload. See [Environment variables](#environment-variables) |
| `OK` NetworkPolicy ... run creates NetworkPolicy ... | Your NetworkPolicies select the chart's pods by label, so they would block KubeDB's pods | Nothing to do. `run` adds matching policies for KubeDB's pods and the KubeDB operator; it never edits yours. `rollback --cleanup` removes them. They are in `adopt/00-networkpolicies.yaml` |
| `WARN` ... sets MILVUS_CONFIG_FILE ... | The chart points Milvus at its own config file | Nothing to do. KubeDB mounts its own config |
| `WARN` ... init container ... not carried over | A chart init container is not copied | For an SR-IOV IP-detect init container, nothing to do: KubeDB adds its own. Otherwise, check what it does |
| `WARN` ... Services ... also select the proxy pods | Another Service, often for metrics, selects the chart's proxies | It stops working once the chart's proxies are gone. Point your monitoring at KubeDB's (see [Monitoring](/docs/guides/milvus/monitoring/overview.md)) |
| `WARN` ... affinity / secondary network ... | A setting that is not carried over | Read it. GPU and SR-IOV settings are covered in [GPU and SR-IOV](/docs/guides/milvus/gpu-sriov/guide.md) |

To check that the etcd server certificate covers the full name (only when etcd uses TLS):

```bash
$ kubectl get secret -n milvus my-etcd-server-tls -o jsonpath='{.data.tls\.crt}' | base64 -d \
    | openssl x509 -noout -ext subjectAltName
X509v3 Subject Alternative Name:
    DNS:*.my-etcd, DNS:*.my-etcd.milvus.svc, DNS:*.my-etcd.milvus.svc.cluster.local
```

If the `.milvus.svc` form is missing, add it to the certificate before you continue.

## Step 3: Get ready for the handover

- **Tell the application owners.** With `overlap`, clients see no outage, but they may see somewhat slower searches while QueryNodes move.
- **Pause anything that changes the cluster:** `helm upgrade`, GitOps sync (Argo CD, Flux) of the chart, and backup CronJobs. A `helm upgrade` during or after the adoption would start the chart's pods again.
- **Pick the QueryNode delay.** Each new QueryNode serves for `--querynode-delay` before an old one stops, so the collections are loaded on it first. Use the load time you measured in the rehearsal (default `1m`). Set it in `adopt/adopt.yaml` as `handover.querynodeDelay`.
- **Remove leftover pods** in phase `Failed` or `Succeeded` (`Error`, `Completed`, `ContainerStatusUnknown`) that match the chart's selectors: `kubectl get pods -n milvus -l app.kubernetes.io/instance=my-release --field-selector=status.phase!=Running`. The command waits for "at most 0 pods" of a role, and such a pod makes it wait until its timeout.
- **Keep a terminal open** for `status` (Step 4).

## Step 4: Adopt with `run`

```bash
$ kubectl dba adopt milvus run -f ./adopt/adopt.yaml --yes
```

Without `--yes`, `run` only shows what it would do. With it, `run` checks everything again and then prints each step as it goes:

```
10:46:16  created Secret my-release-milvus-adopt-config
10:46:17  created ConfigMap my-release-milvus-adopt (adoption state)
10:46:17  created NetworkPolicy milvus/my-etcd-my-release-milvus
10:46:17  created Milvus my-release-milvus, every role at 0 replicas
10:46:23  rendered config matches the running one (storage, etcd root path, WAL, security, ports)
10:46:23  deleted HorizontalPodAutoscaler my-release-milvus-proxy (scaled Deployment my-release-milvus-proxy; rollback recreates it)
10:46:23  == proxy (my-release-milvus-proxy): 3 replicas, overlap
10:46:23  Milvus my-release-milvus proxy -> 1 replicas
10:46:35  Deployment my-release-milvus-proxy -> 2 replicas
10:46:47  Milvus my-release-milvus proxy -> 2 replicas
...
10:47:26  == proxy handed over in 1m3s
10:48:28  == mixcoord handed over in 42s
10:49:19  == datanode handed over in 30s
10:50:51  == streamingnode handed over in 1m12s
11:05:17  == querynode handed over in 14m7s
11:05:37  Milvus my-release-milvus is Ready; adopted in 19m14s
```

While it runs, watch it from another terminal:

```bash
$ kubectl dba adopt milvus status -f ./adopt/adopt.yaml
Adoption of my-release: HandingOver (method overlap). Milvus my-release-milvus: NotReady

ROLE           CHART WORKLOAD                                CHART      KUBEDB     HANDED OVER
proxy          Deployment my-release-milvus-proxy            0/0 Ready  3/3 Ready  true
mixcoord       Deployment my-release-milvus-mixcoord         0/0 Ready  2/2 Ready  true
datanode       Deployment my-release-milvus-datanode         0/0 Ready  2/2 Ready  true
querynode      Deployment my-release-milvus-querynode        4/4 Ready  3/3 Ready  false
streamingnode  Deployment my-release-milvus-streamingnode    0/0 Ready  2/2 Ready  true
```

The Milvus can show `NotReady` while a role has no KubeDB pod yet; that is expected until the last role has moved.

**If `run` stops** (an error, a timeout, a closed terminal, or Ctrl-C): the cluster keeps serving, because every step leaves both old and new pods healthy. Read the last lines, fix the cause, and run the **same command** again. It continues from the step where it stopped. If you would rather give up, go to [Step 6](#step-6-only-if-needed-roll-back).

| `run` stops with | What to do |
|---|---|
| `The config the operator rendered for Milvus ... differs from the running one`, then `no pod was moved` | KubeDB would read data from somewhere else, so it stopped before anything moved. Each difference is printed. Fix the Secret it names (`<name>-adopt-config` or `<name>-object-storage`), often the object storage root path or the etcd root path, and run again. Do not use `--skip-config-check` unless you understand every difference |
| A timeout waiting for KubeDB pods to be Ready | `kubectl get pods -n milvus -l app.kubernetes.io/managed-by=kubedb.com`, then `kubectl describe pod` / `kubectl logs` on the pod that is not Ready. Common causes: no room for the extra pod (Pending), an image pull error, or a NetworkPolicy outside the namespace that blocks the pod |
| A timeout waiting for the operator | `kubectl logs -n kubedb -l app.kubernetes.io/name=kubedb-provisioner --tail=50`. If the operator cannot reach etcd, check the etcd name and certificate (Step 2) |

## Step 5: Check the result

```bash
$ kubectl dba adopt milvus status -f ./adopt/adopt.yaml
Adoption of my-release: Adopted (method overlap). Milvus my-release-milvus: Ready

$ kubectl get milvuses.kubedb.com -n milvus
NAME                VERSION   STATUS   AGE
my-release-milvus   2.6.15    Ready    25m

$ kubectl get svc -n milvus my-release-milvus      # same IP, ports and type as before
```

Then, from a client:

- connect the way your applications do (same address, same TLS, same user);
- compare the number of collections and the row counts with the numbers you took before;
- run a few known searches and check their results;
- ask the application owners to run their smoke tests.

## Step 6 (only if needed): Roll back

The data never moved, so a rollback only changes who runs the pods. It works from any point: during the handover, or after it.

```bash
$ kubectl dba adopt milvus rollback -f ./adopt/adopt.yaml --cleanup --yes
```

It moves each role back in the reverse order, starting a chart pod before it stops a KubeDB pod. Once the chart's proxies are Ready, it points the client Service back at them, with its original type, ports and annotations, and it recreates the HPAs it deleted. `--cleanup` then deletes what the adoption created: the KubeDB PetSets, Services, rendered config, NetworkPolicies and issuer. PVCs and credential Secrets are kept. Expect a short pause in writes while the StreamingNodes move back. A rollback takes longer than the adoption, because each role waits for the chart's pods to be Ready and settle; most of the time is the QueryNode step.

## After the adoption

- **Do not run `helm upgrade` or `helm uninstall` on the old release.** An upgrade starts the chart's pods again next to KubeDB's. An uninstall deletes the client Service that KubeDB now uses. To retire the chart, see [Keep the client endpoint](#keep-the-client-endpoint).
- **Make changes through KubeDB** from now on: [scaling](/docs/guides/milvus/scaling/horizontal-scaling/guide.md), [version update](/docs/guides/milvus/update-version/guide.md), [reconfigure](/docs/guides/milvus/reconfigure/guide.md), [TLS](/docs/guides/milvus/reconfigure-tls/guide.md).
- **Monitoring:** KubeDB's pods carry KubeDB labels, so a ServiceMonitor that selects the chart's pods or metrics Service sees nothing. Use [KubeDB monitoring](/docs/guides/milvus/monitoring/overview.md), or point your ServiceMonitor at the new pods.
- **Backups:** resume the backup jobs you paused.

## What the command takes care of

You do not need to do any of this by hand. This section explains what `plan` reports.

| Running cluster has | The adoption |
|---|---|
| A client Service of type `NodePort` or `LoadBalancer` | Keeps its type, node ports, load balancer IP, source ranges, traffic policy and annotations, through the `primary` service template of the Milvus. Rollback restores them |
| A `HorizontalPodAutoscaler` on a chart workload | Deletes it before any pod moves, so it does not restart the chart's pods; rollback recreates it |
| NetworkPolicies that select the chart's pods | Leaves them alone, and adds policies (labelled `adopt.kubedb.com/release`) that give KubeDB's pods and the KubeDB operator the same access. `rollback --cleanup` removes them |
| A ServiceAccount (for example one bound to an OpenShift SCC) | KubeDB's pods use the same ServiceAccount |
| Credentials in environment variables (`MINIO_ACCESS_KEY_ID`, `MINIO_SECRET_ACCESS_KEY`, `ETCD_AUTH_USERNAME`, `ETCD_AUTH_PASSWORD`) instead of `milvus.yaml` | Reads them, from literal values or from the Secrets they refer to, and puts them in KubeDB's Secrets |
| Other environment variables | Carried over to the same role, except the ones KubeDB sets itself, such as `MILVUS_CONFIG_FILE` |
| Short etcd names in `milvus.yaml` | Adds `.<namespace>.svc`, so the KubeDB operator, which runs in another namespace, can reach etcd |
| Proxy TLS without a CA path | Finds the CA in the certificate's Secret or chain, or takes `--tls-server-ca-file` |

### Options in a file

Instead of repeating flags on every command, put the options of an adoption in one file and pass it with `-f`. `plan --output-dir DIR` writes one, `DIR/adopt.yaml`, with everything it found; review it, adjust it, and use it for the rest:

```bash
$ kubectl dba adopt milvus plan my-release -n milvus --output-dir ./adopt
$ kubectl dba adopt milvus run      -f ./adopt/adopt.yaml --yes
$ kubectl dba adopt milvus status   -f ./adopt/adopt.yaml
$ kubectl dba adopt milvus rollback -f ./adopt/adopt.yaml --yes
```

A complete file, for a cluster whose chart does not set the upstream labels and runs QueryNodes on two GPU pools. This command writes it as `adopt.yaml`:

```bash
cat > adopt.yaml <<'EOF'
apiVersion: cli.kubedb.com/v1alpha1
kind: MilvusAdoption
release: milvus-prod              # replaces the RELEASE argument
namespace: milvus                 # used unless -n is given
name: ""                          # default: the name of the client Service
version: ""                       # default: the MilvusVersion matching the running image
source:
  workloads:                      # or selector / roleLabel for labelled workloads
  - {role: proxy,         kind: Deployment, name: milvus-proxy}
  - {role: mixcoord,      kind: Deployment, name: milvus-mixcoord}
  - {role: datanode,      kind: Deployment, name: milvus-datanode}
  - {role: querynode, group: l40s, kind: Deployment, name: milvus-querynode-l40s}
  - {role: querynode, group: h200, kind: Deployment, name: milvus-querynode-h200}
  - {role: streamingnode, kind: Deployment, name: milvus-streamingnode}
  configFile: ""                  # the effective milvus.yaml, only if it is not mounted
auth:
  authSecret: milvus-root         # basic-auth Secret with the current root password
  rootPasswordFile: ""            # or a file with the password
  etcdAuthSecret: ""              # only if the etcd uses authentication and plan does not find the user
  skipCredentialCheck: false
tls:                              # see "Keep the TLS of the cluster"
  caSecret: ""                    # Secret with the CA and its private key; KubeDB takes over TLS
  issuer: ""                      # or a cert-manager issuer on that CA
  clientSecret: ""                # client certificate for KubeDB, for mTLS with neither of the above
  serverCAFile: ""                # file with the CA clients trust, for server-only TLS with no CA path
restrictedSCC: false              # true on OpenShift
handover:
  method: overlap                 # or stop-start
  querynodeDelay: 10m             # about the time one QueryNode takes to load its data
  settle: 20s
  timeout: 30m
  readyTimeout: 30m
  skipConfigCheck: false
rollback:
  cleanup: true
EOF
```

A flag given on the command line wins over the same option in the file. An unknown key is an error, so a misspelt option is never ignored. `--yes` is never read from the file: a file alone does not start a handover.

### Handover methods

| `--method` | How | Client impact | Extra capacity |
|---|---|---|---|
| `overlap` (default) | Proxy, MixCoord, DataNode, StreamingNode, QueryNode. One pod at a time: start one KubeDB pod, wait until it is Ready, stop one chart pod. A new QueryNode also serves for `--querynode-delay` before an old one stops | No role stops serving. On a copy of a production setup, a client saw no failed request in two adoptions and one rollback. On a small test cluster with single-replica collections, clients sometimes saw a 30 to 60 s stall at a QueryNode swap. No acknowledged write was lost in any run | One pod of one role at a time |
| `stop-start` | MixCoord, DataNode, QueryNode, StreamingNode, Proxy. Stop the chart's pods of a role, then start KubeDB's | Each role is briefly unavailable: searches while QueryNodes reload, writes while StreamingNodes restart | None |

### All options

| Option (flag / file) | Needed |
|---|---|
| `RELEASE` / `release` | Always |
| `-n` / `namespace` | Unless the kubeconfig context already points at the namespace |
| `--yes` | For `run` and `rollback` to act; without it they only show what they would do |
| `--auth-secret` or `--root-password-file` / `auth` | When the root password is not the chart's `defaultRootPassword`; `plan` tells you |
| `--etcd-auth-secret` / `auth.etcdAuthSecret` | When the etcd uses authentication and the user is neither in `milvus.yaml` nor in `ETCD_AUTH_*` |
| `--tls-ca-secret`, `--tls-issuer` or `--tls-client-secret` / `tls` | For KubeDB to take over TLS, or when client mTLS is on; see [Keep the TLS of the cluster](#keep-the-tls-of-the-cluster) |
| `--tls-server-ca-file` / `tls.serverCAFile` | Server-only TLS whose CA `plan` cannot find |
| `--object-storage-ca-secret` or `--object-storage-ca-configmap`, and `--object-storage-address` and `--object-storage-port` / `objectStorage` | When the Milvus must reach the object storage over TLS with a private CA after the adoption; see [Move the object storage to TLS](#move-the-object-storage-to-tls) |
| `--workload` / `source.workloads` (or `--selector`, `--role-label`) | When the workloads do not carry `app.kubernetes.io/instance=RELEASE` and a `component` or `app.kubernetes.io/component` label |
| `--config-file` / `source.configFile` | When the Milvus config is not mounted from a ConfigMap or Secret |
| `--querynode-delay` / `handover.querynodeDelay` | Recommended: the time one QueryNode takes to load its collections |

Everything else has a default. The version is read from the running image (`milvusdb/milvus:v2.6.15-gpu` selects MilvusVersion `2.6.15-gpu`); give `--version` only for an image pinned by digest or with a custom tag. The Helm chart version does not matter: the command reads the workloads, ConfigMap and Service the chart created, not Helm.

## Keep the TLS of the cluster

Clients keep working through an adoption: they trust the same CA and connect to the same name. When KubeDB can issue from that CA, it takes over TLS completely, including renewal and `ReconfigureTLS`. `plan` reads the running config and picks one of three cases:

| The cluster has | What the adoption does |
|---|---|
| A cert-manager issuer on the CA clients trust | Sets `spec.tls.issuerRef` to it. KubeDB issues and renews the server and client certificates. `plan` finds the issuer by itself when the running certificate came from cert-manager; otherwise give `--tls-issuer` |
| The CA Secret, with its private key, and no issuer | Give `--tls-ca-secret`. `run` creates the Issuer `<name>-ca` from that Secret, then as above. `rollback --cleanup` removes the Issuer and leaves the Secret |
| Server-only TLS (`tlsMode: 1`) with no `tls.caPemPath` | Finds the CA in `ca.crt` of the certificate's Secret, or at the end of the certificate chain; otherwise give it with `--tls-server-ca-file`. Then as the next row |
| Neither | Uses the running certificate as it is, through `spec.tls.existingSecrets.server`. If its Secret does not have the keys `tls.crt`, `tls.key` and `ca.crt`, it is copied to `<name>-tls-server`, which `rollback --cleanup` removes. Renewing it stays with you, and a `ReconfigureTLS` rotation is refused |

TLS that is off on a connection stays off: switching it on during a handover would split the old pods from the new ones. Do that afterwards with a `ReconfigureTLS` request. An etcd that uses TLS keeps its client certificate, through `spec.metaStorage.clientTLSSecret`, because KubeDB does not manage that etcd.

```bash
# Create the Issuer from the CA Secret
$ kubectl dba adopt milvus plan my-release -n demo --tls-ca-secret milvus-ca --output-dir ./adopt
# Or use an issuer that exists
$ kubectl dba adopt milvus plan my-release -n demo --tls-issuer ClusterIssuer/corporate-ca --output-dir ./adopt
```

KubeDB's certificates cover the client Service name. Any other name in the running certificate, such as an ingress host, is carried over to `spec.tls.certificates`, and `plan` lists them.

The new certificate must chain to the CA clients already trust, so this is checked twice:

- `plan` stops if a CA issuer or `--tls-ca-secret` is not the CA that signed the running certificate. It cannot read the CA of a `ClusterIssuer` or of an issuer that is not a CA issuer, so it warns.
- `run` waits for the certificates and checks them **before any pod moves**. It stops if they do not verify against the running CA, or if the issuer does not fill `ca.crt`, which KubeDB needs to reach Milvus. An ACME issuer does not, so use the third case there.

When KubeDB does not issue the certificates, `plan` also stops if:

- the running certificate does not cover the client Service name in all three forms (`<name>`, `<name>.<namespace>.svc` and `<name>.<namespace>.svc.cluster.local`), which KubeDB connects to,
- client and internal TLS use different certificates, because KubeDB mounts one for both,
- client mTLS is on and no client certificate is given with `--tls-client-secret`.

In every case `plan` stops if a certificate and key do not form a pair, a certificate does not verify against its CA, or a certificate file does not come from a Secret or ConfigMap, for example a `hostPath`. It warns when a certificate expires within 30 days.

Three things to know:

- A client that pins the server certificate itself, rather than trusting the CA, breaks when KubeDB issues a new one. Use the third case for it.
- Milvus refuses to serve the RESTful API on the gRPC port when TLS is on, and the proxy exits with `tls mode must be 0`. A cluster with TLS therefore already sets `proxy.http.port`, and the adoption keeps it.
- With client mTLS, `plan` has no client certificate to log in with, so it cannot check the root credentials and warns instead. Make sure of them yourself.

Without `kubectl dba`, set the same fields on the Milvus object:

```yaml
spec:
  tls:
    issuerRef:                  # or existingSecrets.server.name, with the keys tls.crt, tls.key, ca.crt
      apiGroup: cert-manager.io
      kind: Issuer
      name: milvus-ca
    external:
      mode: TLS                 # the running common.security.tlsMode: 1 is TLS, 2 is mTLS
    internal:
      mode: TLS                 # only if common.security.internaltlsEnabled is true
```

Remove `tls`, `internaltls`, `common.security.tlsMode` and `common.security.internaltlsEnabled` from the carried `milvus.yaml`: it wins over what the operator renders, so the old paths would point at files the new pods do not have.

## Move the object storage to TLS

The running cluster may reach its object storage over plain HTTP, and the new Milvus may have to use TLS with a private CA. This is independent of the TLS above, which is between clients and Milvus. Give the CA with `--object-storage-ca-secret NAME[/KEY]` or `--object-storage-ca-configmap NAME[/KEY]` (the key defaults to `ca.crt`; the Secret or ConfigMap must be in the namespace of the Milvus, because the pods mount it), and the TLS endpoint with `--object-storage-address` and `--object-storage-port` when it differs from the running one. An address or port without a CA is refused.

```bash
$ kubectl dba adopt milvus plan my-release -n demo \
    --object-storage-ca-secret s3-ca \
    --object-storage-address s3.example.com --object-storage-port 443 --output-dir ./adopt
```

With a CA flag the adoption:

- sets `spec.objectStorage.tls.caSecret` (or `caConfigMap`), so KubeDB mounts the CA, sets `minio.useSSL: true` and points `minio.ssl.tlsCACert` at it,
- writes `useSSL: "true"` and the new address and port to the Secret `<name>-object-storage`,
- leaves `minio.useSSL`, `minio.ssl` and, when you give a new endpoint, `minio.address` and `minio.port` out of the carried `milvus.yaml`, because the carried config wins over what the operator renders and would keep the new pods on plain HTTP,
- expects the rendered config to differ from the running one in exactly those settings, and stops on anything else.

`plan` checks that the CA exists, has the key, parses as PEM and is not expired. It cannot reach the object storage, so `run` tests it before it creates anything: a short-lived Pod runs the Milvus image, which has `curl`, with the CA mounted, and opens a TLS connection to the endpoint. A wrong CA, a host the certificate does not name, or an endpoint the cluster cannot reach stops `run` with `nothing was created or moved`, and the Pod is removed. Pass `--skip-object-storage-check` to skip it. The bucket and root path stay as they are, so the old pods and the new pods read the same data while both run.

If `rollback` finds that the KubeDB pods of a role are not all Ready, for example because they crash on a bad setting, it does not wait for the PetSet to scale down in order, which it never would. It starts the chart's workload first and then deletes the PetSet.

Without the flags nothing changes. To switch an adopted Milvus to TLS later, set `spec.objectStorage.tls` and the new address, and remove `minio.useSSL` and `minio.address` from the Secret `<name>-adopt-config`.

## Environment variables

`plan` reads the environment variables of the Milvus container of each chart workload, and `run` copies them to the same role of the new Milvus (`podTemplate`, container `milvus`). Plain values are copied as they are. A value from a Secret or ConfigMap (`valueFrom`, or `envFrom`) is copied as a reference. `plan` lists the names, never the values, and gives an `ERROR` if a referenced Secret, ConfigMap or key does not exist in the namespace, because the new pods would not start.

`MINIO_ACCESS_KEY_ID`, `MINIO_SECRET_ACCESS_KEY`, `ETCD_AUTH_USERNAME` and `ETCD_AUTH_PASSWORD` are also read for their values when `milvus.yaml` has no credentials: the object storage keys go to the Secret `<name>-object-storage`, and the etcd user to a new Secret `<name>-etcd-auth`.

A variable the KubeDB operator sets itself (`MILVUS_CONFIG_FILE`, `MINIO_PORT`, `MILVUS_USER`, `MILVUS_PASSWORD`, `MILVUS_ETCD_USER`, `MILVUS_ETCD_PASSWORD`, and `MILVUS_CONF_<SECTION>_IP` on a role with an SR-IOV network) is left out with a `WARN`, so the chart's value does not override the operator's.

## GPU and SR-IOV settings

`plan` maps the secondary networks of each chart workload to `spec.topology.distributed.<role>.network.sriov`. From the `k8s.v1.cni.cncf.io/networks` annotation it takes the network (`attachmentRef`) and the interface, and a second entry becomes the `gds` network. It finds the device resource of each network in the `k8s.v1.cni.cncf.io/resourceName` annotation of the NetworkAttachmentDefinition, or, when the pod has one network and one device, takes that device. `rdma/*` resources become `rdmaResourceName`. The GPU count, resource name, node selector and tolerations become `gpu`. KubeDB then generates its own advertise-IP init container, which writes the address of `net1` for Milvus.

`plan` does not guess. If a network cannot be tied to one device, or the network is in another namespace, it prints what it found and leaves `network` out; set it by hand, as in the [GPU and SR-IOV](/docs/guides/milvus/gpu-sriov/guide.md) guide. KubeDB expects `network.sriov` on all five roles when it is on one, so check that `plan` mapped every role that has a secondary network. The init container of the chart, the security context and any other pod setting are not carried over.

## The contract

Each row is a way an adoption can go wrong silently. Gather the current values from the running cluster first: its effective `milvus.yaml`, its Services, PVCs and pod specs.

| Field | Set it to | What happens otherwise |
|---|---|---|
| `spec.metaStorage.externallyManaged` | `true` | KubeDB creates a new, empty etcd |
| `spec.metaStorage.endpoints` | The current etcd client endpoints. One Service address is enough | The operator cannot reach the metadata |
| `spec.metaStorage.rootPath` | The current `etcd.rootPath` (the Milvus default is `by-dev`) | KubeDB defaults it to `<name>-etcd`. Milvus starts on an empty metadata tree and looks healthy but empty |
| `spec.metaStorage.authSecret`, `clientTLSSecret` | Only if the etcd uses auth or TLS | Connection fails |
| `spec.objectStorage.configSecret` | A Secret holding every non-default key of the current `minio:` section: `address`, `port`, `useSSL`, `bucketName`, `rootPath`, `useIAM`, `cloudProvider`, `region` and the credentials | KubeDB defaults `rootPath` to `files`, `useSSL` and `useIAM` to `false`. Segments are read from the wrong place |
| `spec.configuration.secretName` | A Secret whose `milvus.yaml` key holds the current effective config, without the `etcd` section (the Milvus object sets the etcd endpoints and root path). Keep the `woodpecker` section as it is, with `storage.type: minio` | KubeDB's own defaults apply, for example `quotaAndLimits.enabled: true`. KubeDB's WAL defaults replace the whole `woodpecker` section, so dropping it loses settings such as `woodpecker.storage.rootPath` and can move where the write-ahead log is read from |
| `proxy.http.port` in the carried `milvus.yaml` | `""` if clients use the RESTful API on the gRPC port (the Milvus default) | KubeDB defaults the REST API to port 8080. A running cluster serves it on 19530, so REST clients would break |
| `spec.authSecret` | A `kubernetes.io/basic-auth` Secret with the **current** root user and password | Milvus applies a root password only on first start. A new password does not reach the running cluster, and the health checker cannot log in |
| `spec.disableSecurity` | `true` only if the cluster runs without authentication | Clients that connect without credentials break |
| `metadata.name` | The name of the Service clients use today, if possible | The proxy Service is named after the Milvus. If a Service of that name exists, KubeDB takes it over and points it at the new proxies, so clients keep their address |
| `spec.tls` | Only if the cluster uses client or internal TLS; see [Keep the TLS of the cluster](#keep-the-tls-of-the-cluster) | KubeDB pods serve plain text and clients that use TLS fail |
| `spec.healthChecker.disableWriteCheck` | `true` | The health checker creates a `health_check_test` collection and writes to it every period |
| `spec.autoOps.disabled` | `true`, if every change must go through your own change control | The ops manager can propose version updates and credential rotations for the database |
| `spec.deletionPolicy` | `DoNotTerminate` | Deleting the object would delete the workloads |
| `kubedb.com/milvus-orphan-on-delete` annotation | `"true"` | Without it there is no clean way to hand the cluster back. See [Hand the cluster back](#hand-the-cluster-back) |

Also check:

- The StreamingNode PVC. KubeDB names it `data-<name>-streamingnode-<ordinal>`. With Woodpecker on object storage it holds no data that must survive, but confirm that before the handover. If it does, pre-create PVCs with those names from the existing volumes.
- The pod user. KubeDB images run as UID 1000 (`spec.restrictedSCC: true` lets OpenShift assign it). Volumes written as root by the old pods must be writable by the new user.
- No `MilvusArchiver` selects the namespace. The archiver needs a KubeDB-managed etcd and is rejected for an externally managed one.
- GPU and SR-IOV settings, if used: `plan` maps them (see [GPU and SR-IOV settings](#gpu-and-sr-iov-settings)); check the result against [GPU and SR-IOV](/docs/guides/milvus/gpu-sriov/guide.md). Remove any advertise-IP init container of your own; KubeDB adds its own.

## Keep the client endpoint

Name the Milvus after the Service your clients use. KubeDB then takes that Service over instead of creating a new one:

- The Service keeps its name and cluster IP, so DNS and IP-based clients are unaffected.
- Its selector moves to the KubeDB proxies only once at least one of them is Ready. Until then it keeps serving from the old proxies, so new connections are never left without endpoints. It gets no owner reference, so it is not deleted with the Milvus.
- KubeDB sets three ports: `proxy` (19530), `metrics` (9091) and `http` (8080). A port that shares a name, or a number and protocol, with one of these is replaced. Every other port is kept as it is.
- Labels, annotations and the Service type come from KubeDB and `spec.serviceTemplates`. `kubectl dba adopt milvus` writes the `primary` template for you from the running Service (type, node ports, load balancer IP and source ranges, traffic policy, annotations).

When you adopt by hand and clients use another port number, or the Service is a `LoadBalancer` or `NodePort`, describe it in the `primary` service template. Ports in the template are matched by name:

```yaml
spec:
  serviceTemplates:
    - alias: primary
      metadata:
        annotations:
          # copy the annotations the Service carries today, e.g. for the load balancer
      spec:
        type: LoadBalancer
        ports:
          - name: proxy
            port: 19531        # the port clients use today
            nodePort: 31953    # only for NodePort/LoadBalancer, to keep the node port
```

Inside the pods the proxy always listens on 19530; the template only changes the Service side. So do not carry a different `proxy.port` in the `milvus.yaml` you give KubeDB.

When you later retire the chart, do not run `helm uninstall`: Helm deletes every object in its release, including the Service KubeDB now uses. Delete the chart's other objects one by one, then remove the release record with `kubectl delete secret -l owner=helm,name=<release>`.

## Before you create the Milvus

- Check the write-ahead log the cluster really uses: `mq.type` (or `messageQueue`) in its effective `milvus.yaml` must be `woodpecker`, and the StreamingNode logs must show `walName=woodpecker`. Some charts default cluster mode to Pulsar even when `woodpecker.storage` settings are present; the upstream Milvus Helm chart needs `woodpecker.enabled: true`.
- KubeDB creates headless Services named `<name>-mixcoord`, `<name>-datanode`, `<name>-querynode` and `<name>-streamingnode`. A Service of one of these names left by the chart that is **not** headless cannot be converted (a Service's cluster IP is immutable), and KubeDB reports it. Milvus components reach each other through their etcd sessions, not through these Services, so delete such a Service before you create the Milvus.
- Remove leftover pods in phase `Failed` or `Succeeded` (for example `Error`, `Completed` or `ContainerStatusUnknown` pods from an earlier run) that match the chart's selectors before `run` or `rollback`. The command waits for "at most 0 pods" of a role and otherwise runs into its 15-minute timeout.
- If you rehearse with a second, temporary Milvus object, give it its own copy of the auth Secret. KubeDB records on an auth Secret which Milvus uses it, and a second Milvus on the same Secret is not supported: it can stay `Provisioning` without an event.

## Prepare the Secrets

```bash
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/adopt/yamls/object-storage-secret.yaml
$ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/adopt/yamls/auth-secret.yaml
$ kubectl create secret generic -n demo milvus-current-config --from-file=milvus.yaml=./current-milvus.yaml
```

## Hand over the workloads by hand

This is what `kubectl dba adopt milvus run` does; follow it only if you cannot use the command. The sections from here on are the reference for that case.

The pods of one role, old and new, can run side by side for the length of a handover: every Milvus 2.6 component registers its own session in etcd, MixCoord runs active-standby, and the other roles share work across their pods. So a role can move either by starting the KubeDB pods before stopping the old ones (overlap, no client impact, needs room for the extra pods), or by stopping the old ones first (stop-start, a short gap per role).

### Staged, one role at a time

1. Create the Milvus with every role at `replicas: 0`. KubeDB validates the metadata store, renders the config and creates empty PetSets and the Services. Nothing runs yet:

   ```bash
   $ kubectl apply -f https://github.com/kubedb/docs/raw/{{< param "info.version" >}}/docs/guides/milvus/adopt/yamls/milvus-adopt.yaml
   ```

2. Compare the rendered config with the running one before any pod moves:

   ```bash
   # the rendered config Secret is named <name>-<last six characters of the Milvus UID>
   $ MV_UID=$(kubectl get milvuses.kubedb.com -n demo milvus -o jsonpath='{.metadata.uid}')
   $ kubectl get secret -n demo milvus-${MV_UID: -6} -o jsonpath='{.data.milvus\.yaml}' | base64 -d > rendered.yaml
   $ diff <(yq -P 'sort_keys(..)' current-milvus.yaml) <(yq -P 'sort_keys(..)' rendered.yaml)
   ```

   Every difference in `etcd`, `minio`, `common.security` and the role sections must be explained before you continue.

3. Overlap: for each role, in the order Proxy, MixCoord, DataNode, StreamingNode, QueryNode, start the KubeDB pods, wait until they are Ready, then stop the old ones. Move QueryNodes one at a time (KubeDB to 1, wait Ready and let it serve a while, old to N-1, and so on), so at most one extra QueryNode runs:

   ```bash
   $ kubectl patch milvuses.kubedb.com -n demo milvus --type=merge -p '{"spec":{"topology":{"distributed":{"mixcoord":{"replicas":2}}}}}'
   # the pods appear a few seconds after the patch; kubectl wait fails if none exist yet
   $ until kubectl get pod -n demo -l app.kubernetes.io/instance=milvus,kubedb.com/role=mixcoord -o name | grep -q .; do sleep 2; done
   $ kubectl wait -n demo --for=condition=Ready pod -l app.kubernetes.io/instance=milvus,kubedb.com/role=mixcoord --timeout=15m
   # then stop the old workload of the role; its PVCs are kept
   $ kubectl scale -n demo deployment/<old-mixcoord> --replicas=0
   $ kubectl wait -n demo --for=delete pod -l <old-mixcoord-selector> --timeout=10m
   ```

   Stop-start: for each role, in the order MixCoord, DataNode, QueryNode, StreamingNode, Proxy, stop the old workload first, wait until its pods are gone, then raise the KubeDB role.

   Move to the next role once the new pods are Ready. While the KubeDB proxies are at 0 the Milvus reports `NotReady`; that is expected.

### Single window

Scale every old workload to 0, then apply the Milvus with the final replicas. This is simpler, and the whole cluster is unavailable until the QueryNodes have loaded the collections.

## Validate

```bash
$ kubectl get milvuses.kubedb.com -n demo milvus
$ kubectl get milvuses.kubedb.com -n demo milvus -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
```

Then, from a client, check the collection count against the number taken before the handover, run known queries with known results, and run a smoke test from each application.

## Roll back

The data never moved, so a rollback only changes who runs the pods. `kubectl dba adopt milvus rollback` does it; by hand:

1. Make sure the annotation `kubedb.com/milvus-orphan-on-delete: "true"` is set, set `spec.deletionPolicy` to `Halt`, and delete the Milvus. Its pods keep serving under their PetSets, and the operator no longer moves the client Service.
2. For each role, in the order QueryNode, StreamingNode, DataNode, MixCoord, Proxy: scale the old workload back up, wait until its pods are Ready, then scale the KubeDB PetSet to 0.
3. Before the proxy PetSet goes to 0, point the client Service back at the old proxies: its original selector, and ports whose `targetPort` the old proxy pods define (KubeDB's ports target the port names `proxy`, `metrics` and `http` of its own pods). Replace the selector instead of merging into it, because a merge patch keeps the KubeDB keys and the Service then selects no old proxy:

   ```bash
   $ kubectl patch svc -n demo milvus --type=json -p '[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/instance":"RELEASE","app.kubernetes.io/name":"milvus","component":"proxy"}}]'
   ```

   Use the selector of your chart's proxy pods in place of the example value.

## Hand the cluster back

With the annotation `kubedb.com/milvus-orphan-on-delete: "true"` set, deleting the Milvus no longer deletes the cluster. Before it lets the object go, the operator removes the Milvus owner reference from the PetSets, Services, config Secret, ServiceAccount, Role and RoleBinding (and from a KubeDB-managed meta etcd, if one is used), and keeps PVCs and Secrets as with `deletionPolicy: Halt`, whatever the policy says. The pods keep serving under the PetSet controller.

```bash
$ kubectl patch milvuses.kubedb.com -n demo milvus --type=merge -p '{"spec":{"deletionPolicy":"Halt"}}'
$ kubectl delete milvus -n demo milvus
$ kubectl get petset,pods,svc -n demo -l app.kubernetes.io/instance=milvus
```

`DoNotTerminate` still blocks deletion, which is why the policy is changed first. Keep the PetSet controller installed while the pods are run by PetSets. To move the cluster back to a chart, start its workloads role by role while scaling the PetSets down, in the same order as the handover.
