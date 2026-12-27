# Migrating Confluent Platform from x86 to LinuxONE

This repository demonstrates a practical path for **migrating a Kafka workload off x86 and onto IBM LinuxONE** using Confluent Platform on Red Hat OpenShift.

It stands up Confluent Platform on a LinuxONE cluster, connects it to an existing x86-based Confluent Platform instance using **Cluster Linking**, and mirrors a live topic across — establishing the LinuxONE cluster as a working replica that a migration can cut over to.

![cluster-linking](images/x86_to_linuxone_cluster_link_v3.svg)

## Why this matters

Teams running Kafka on x86 who want to move to LinuxONE whether for consolidation, perormance improvements, proximity to data and applications on Z, or for LinuxONE's availability and security profile, need a way to move data without downtime.

This repo shows that:

- **Confluent Platform runs unmodified on LinuxONE.** The same operator, the same custom resources, the same container image manifests
- **Data is mirrored with Cluster Linking.** Confluent's native broker-to-broker replication mirrors topics from the x86 source to the LinuxONE target with no separate tooling or storage-based replication required
- **The cutover is incremental.** The LinuxONE cluster runs alongside the x86 cluster as a continuously-updated replica. Producers and consumers can be moved over on their own schedule. The cluster link keeps the target current until they teams are ready to decommission or repurpose the x86 infrastructure.

The end state of this demo is a Kafka topic originally deployed and active on x86 being replicated to on LinuxONE without data loss  or downtime.

This process is also useful for non-migration efforts including disaster recovery, data sharing and replication to disparate geographies, and aggregation of data from disparate Kafkas.

## How the migration works

```
  EXISTING x86 cluster                     NEW LinuxONE cluster
  (migrate FROM)                           (migrate TO)
  ┌────────────────────────┐               ┌────────────────────────┐
  │  Confluent Platform    │               │  Confluent Platform    │
  │  (already running)     │               │  (this repo deploys)   │
  │                        │               │                        │
  │  Kafka (3 brokers)     │               │  Kafka (3 brokers)     │
  │   └─ elastic-0 topic   │               │   └─ elastic-0 (mirror)│
  │                        │   Cluster     │                        │
  │  External Routes ──────┼──── Link ─────┼──> ClusterLink CR      │
  │  (TLS passthrough)     │   (TLS, 443)  │      pulls from source  │
  │                        │               │                        │
  │  producers / consumers │               │  cutover target        │
  └────────────────────────┘               └────────────────────────┘

  Step 1: deploy LinuxONE cluster + establish link  (this repo)
  Step 2: LinuxONE mirrors topics, stays current    (this repo)
  Step 3: move producers/consumers to LinuxONE      (your migration plan)
  Step 4: decommission x86                          (your migration plan)
```

This repository covers **Phases 1 and 2** — building the LinuxONE target and proving the replication link works. Phases 3 and 4 are the consumer/producer cutover and x86 decommission, which depend on your specific applications and are out of scope.

In the demo, a sample producer is run on the x86 cluster writing into the `elastic-0` topic. A `ClusterLink` custom resource is then created in the LinuxONE cluster that connects to the x86 cluster's external routes and mirrors `elastic-0` into the new Kafka instance.

## What gets deployed

On the **LinuxONE (target)** cluster, this repo deploys a complete Confluent Platform environment:

- Kafka in KRaft mode (3 brokers)
- Schema Registry, ksqlDB, REST Proxy
- Control Center
- A `ClusterLink` resource that pulls topics from the x86 source

On the **x86 (source)** cluster — assumed to be an existing instance — the only change required is exposing the Kafka brokers externally via TLS-enabled OpenShift Routes so the LinuxONE cluster can reach them. The runbook includes a sample x86 deployment so the procedure can be walked end-to-end from scratch, but in a real migration the source already exists and only the Route exposure step applies.

## Repository contents

| File | Purpose |
|---|---|
| `README.md` | This file |
| `cluster-linking-runbook.md` | Step-by-step runbook: deploy the LinuxONE target, expose the x86 source, establish the link, verify replication |
| `confluent-platform-c3++.yaml` | Confluent Platform deployment — KRaft, Kafka, Schema Registry, ksqlDB, REST Proxy, Control Center. Deploys the LinuxONE target; also used to stand up an x86 source if you don't already have one. |
| `confluent-platform-ibm-z.yaml` | Optional alternative for the LinuxONE target, with the latest images from IBM's registry (`cp.icr.io`). Needs a pull secret; see the note under [Prerequisites](#prerequisites). |
| `producer-app-data.yaml` | Sample producer `StatefulSet` and the `elastic-0` `KafkaTopic` — generates messages into the x86 source topic |
| `kafkarestclass.yaml` | `KafkaRestClass` resource referenced by the Cluster Link. Applied on the LinuxONE target. |
| `clusterlink.yaml` | The `ClusterLink` custom resource that drives the migration replication. Applied on the LinuxONE target. |

## Prerequisites

- An **existing x86 Confluent Platform on OpenShift** to migrate from. If you don't have one, the runbook stands up a sample source so the procedure can be walked end-to-end
- A **LinuxONE (s390x) OpenShift cluster** to migrate to
- Outbound network connectivity from the LinuxONE cluster to the x86 cluster's OpenShift Route endpoints
- `oc` CLI, `helm`, and `openssl` installed locally
- Cluster-admin on both clusters

> **Using the latest images from IBM's registry?** The default files use public Docker Hub images, which need no login. The newer images in `confluent-platform-ibm-z.yaml` are on `cp.icr.io` and need a pull secret made from an IBM entitlement key. The runbook has [the extra steps](./cluster-linking-runbook.md#optional-use-the-latest-images-from-ibms-registry).

## Procedure

The full procedure is in **[`cluster-linking-runbook.md`](./cluster-linking-runbook.md)**.

In brief:

1. Deploy Confluent Platform on the LinuxONE cluster.
2. Expose the existing x86 cluster's Kafka via TLS-enabled OpenShift Routes.
3. Link the destination LinuxONE cluster to the source x86 cluster.
4. Confirm the topic appears on LinuxONE and stays continuously replicated — the target is now ready for application cutover.