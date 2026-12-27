# Confluent Platform Cluster Linking: x86 Source → s390x (LinuxONE) Destination

End-to-end runbook for deploying two Confluent Platform clusters on OpenShift and establishing a Cluster Link that mirrors a topic from an x86 source cluster to an IBM LinuxONE (s390x) destination cluster.

## Overall notes

- All work happens in the `confluent` namespace on both clusters.
- "Source" = x86 cluster
- "Destination" = LinuxONE/s390x cluster, which pulls mirror topics from the source
- Commands are explicit about which cluster they run on. The most common mistake I made when developing this procedure was running a command against the wrong cluster. Check `oc whoami --show-server` whenever you switch.

## Requirements

- **An x86 OpenShift cluster** to act as the source
- **An IBM LinuxONE OpenShift cluster** to act as the destination
- **Network connectivity** from the destination cluster to the source cluster's OpenShift Route endpoints (the source's `*.apps.<domain>` hostnames must be resolvable and reachable from the destination's pod network)
- **Cluster-admin** on both clusters
- `oc`, `helm`, and `openssl` installed on the workstation you run this from
- Outbound access from both clusters to `packages.confluent.io` (Helm chart) and DockerHub for the Confluent images
- Only if you use the latest images from IBM's registry: an IBM entitlement key, and outbound access from the destination cluster to `cp.icr.io`

If you are an IBMer, you can obtain OCP clusters through IBM TechZone, the "OpenShift Cluster OCPv IBM Cloud" and "OpenShift on IBM Z" environments satisfy the x86 and s390x requirements respectively, but any equivalently-sized OpenShift clusters will do.

## Files referenced

- `confluent-platform-c3++.yaml` — full Confluent Platform (KRaft, Kafka, ControlCenter, etc.). Used on **both** clusters
- `confluent-platform-ibm-z.yaml` — optional alternative for the **destination**, with newer images from IBM's registry. See [Optional: use the latest images from IBM's registry](#optional-use-the-latest-images-from-ibms-registry)
- `kafkarestclass.yaml` — `KafkaRestClass` named `default`. Used on the **destination**
- `clusterlink.yaml` — the `ClusterLink` CR. Applied on the **destination**
- `producer-app-data.yaml` — sample producer + `elastic-0` topic. Used on the **source**

Note: the YAML files take care of most of the configuration. This runbook only covers the steps that cannot be baked into a static file — cluster setup, certificate generation, cross-cluster secret copying, and the one Kafka CR patch that exposes the external listener.

---

*If you already have an x86 Confluent Platform cluster you want to use as the source, skip this part — only Part 3 (exposing it externally) applies to an existing cluster.*

## Part 1 — Deploy Confluent Platform on the source cluster (x86)

1. Connect to your x86 OpenShift cluster

    ```bash
    oc login --server <your_x86_cluster>
    ```
    
    Confirm you are connected to the source (x86) cluster

   ```bash
   oc whoami --show-server
   ```

2. Clone this repo containing the YAML files:
   ```bash
   git clone https://github.com/mmondics/Confluent-LinuxONE-Mirror
   ```

3. Create a new project:
   ```bash
   oc new-project confluent
   ```

4. Grant elevated permissions. The CFK pods and the sample producer do not set a `serviceAccountName`, so they fall back to the `default` service account. Both `confluent-for-kubernetes` and `default` need `anyuid`:
   ```bash
   oc adm policy add-scc-to-user anyuid -z confluent-for-kubernetes -n confluent
   
   oc adm policy add-scc-to-user anyuid -z default -n confluent
   ```

5. Deploy the CFK operator:

    ```bash
    helm repo add confluentinc https://packages.confluent.io/helm
    helm repo update
    helm upgrade --install confluent-operator confluentinc/confluent-for-kubernetes
    ```

    Wait for the operator pod: 
    
    ```bash
    oc get pods -n confluent -w
    ```

6. Deploy Confluent Platform:

    ```bash
    oc apply -f confluent-platform-c3++.yaml
    ```

    Wait for all pods Ready
    
    ```bash
    oc get pods -n confluent
    ```

    This may take ~5–10 minutes. The deployment is complete when the operator, `controlcenter-0`, three `kafka-*`, three `kraftcontroller-*`, `kafkarestproxy-0`, `ksqldb-0`, and three `schemaregistry-*` pods all Running.

    ```bash
    oc get pods -n confluent
    NAME                                  READY   STATUS    RESTARTS      AGE
    confluent-operator-867565b77f-9g2w8   1/1     Running   0             28m
    controlcenter-0                       3/3     Running   0             7m25s
    kafka-0                               1/1     Running   0             6m40s
    kafka-1                               1/1     Running   0             6m40s
    kafka-2                               1/1     Running   0             6m40s
    kafkarestproxy-0                      1/1     Running   0             5m55s
    kraftcontroller-0                     1/1     Running   0             7m26s
    kraftcontroller-1                     1/1     Running   0             7m26s
    kraftcontroller-2                     1/1     Running   0             7m26s
    ksqldb-0                              1/1     Running   0             5m55s
    schemaregistry-0                      1/1     Running   0             5m55s
    schemaregistry-1                      1/1     Running   0             5m55s
    schemaregistry-2                      1/1     Running   0             5m55s
    ```

    *Note: ControlCenter may need one pod restart after initial apply if it lost the race with Kafka startup*

7. Create the sample producer and topic:
   
   ```bash
   oc apply -f producer-app-data.yaml
   ```

    A pod named `elastic-0` should come up Running and start producing into the `elastic-0` topic.

8. Open the Control Center console:
   
   ```bash
   oc get routes -n confluent
   ```
   
9. Find the `controlcenter` route host and browse to `https://<controlcenter-host>`.

10. Select the cluster, open **Topics**, confirm `elastic-0` exists and message count is climbing.

![source-topic](images/source-topic.png)
---

## Part 2 — Deploy Confluent Platform on the destination cluster (LinuxONE / s390x)

1. Connect to your LinuxONE OpenShift cluster:

    ```bash 
    oc login --server <your_linuxone_cluster>
    ```

    Confirm you are on the destination, not the source
    
    ```bash
    oc whoami --show-server
    ```

1. Repeat the project, SCC, and operator steps from Part 1:
  
    ```bash
    oc new-project confluent
    
    oc adm policy add-scc-to-user anyuid -z confluent-for-kubernetes -n confluent

    oc adm policy add-scc-to-user anyuid -z default -n confluent

    helm upgrade --install confluent-operator confluentinc/confluent-for-kubernetes
    ```

1.  Wait for the operator pod to show as running and ready

1. **Deploy Confluent Platform on the destination too:**

    ```
    oc apply -f confluent-platform-c3++.yaml
    ```

    *Note: this uses public images from Docker Hub. To use the latest images from IBM's registry (`cp.icr.io`) instead, you need a pull secret first. Follow [the optional section below](#optional-use-the-latest-images-from-ibms-registry) in place of this step.*

1. As before, wait for all pods to show as running and ready.

You now have Confluent Platform running on LinuxONE. Notice that you used the same exact Helm chart and YAML files as you did when deploying on x86.

### Optional: use the latest images from IBM's registry

`confluent-platform-ibm-z.yaml` deploys the same components as `confluent-platform-c3++.yaml`, but with Confluent Platform 8.4.1 images built for IBM Z and LinuxONE. They are hosted on `cp.icr.io`, which **requires a login**. Without one, pods stay in `ImagePullBackOff` with an `unauthorized` error. The Docker Hub images used in the rest of this runbook don't need this.

1. Copy your entitlement key from the [IBM container software library](https://myibm.ibm.com/products-services/containerlibrary). Your IBM account must be entitled to the Confluent images.

1. Check whether the cluster already has a login for `cp.icr.io`. If this prints `cp.icr.io`, skip the next step:

    ```bash
    oc -n openshift-config get secret pull-secret \
      -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | grep -o '"cp.icr.io"'
    ```

1. Create the pull secret, and let the `default` service account use it. The Confluent pods run as that account. The username is always `cp`:

    ```bash
    oc -n confluent create secret docker-registry ibm-entitlement-key \
      --docker-server=cp.icr.io \
      --docker-username=cp \
      --docker-password=<your_entitlement_key>

    oc -n confluent secrets link default ibm-entitlement-key --for=pull
    ```

1. Deploy Confluent Platform with the IBM Z file instead of `confluent-platform-c3++.yaml`:

    ```bash
    oc apply -f confluent-platform-ibm-z.yaml
    ```

If Confluent Platform is already running from `confluent-platform-c3++.yaml`, don't apply the whole file at once. Upgrade one resource at a time, and wait for its pods to be ready before the next: `KRaftController`, then `Kafka`, then the others.

---

## Part 3 — Expose the source cluster externally

All steps in this part run on the **source (x86)** cluster.

The source's brokers must be reachable from the destination. This is done with OpenShift Routes, which require TLS — Routes only carry non-HTTP traffic with TLS passthrough, so the brokers must present a server certificate.

### 3.1 — Create a CA secret

CFK's `autoGeneratedCerts: true` setting does **not** generate a CA on its own. It expects a CA (cert + private key) to already exist in a secret named `ca-pair-sslcerts`, and uses that CA to sign the per-broker certs it generates. If the secret is missing when `autoGeneratedCerts` is enabled, the operator loops on `Secret "ca-pair-sslcerts" not found`.

Generate a self-signed CA and create the secret:

```bash
openssl genrsa -out ca-key.pem 2048
openssl req -new -x509 -nodes -days 3650 \
  -key ca-key.pem -out ca.pem \
  -subj "/CN=confluent-lab-ca/O=lab/C=US"

oc create secret tls ca-pair-sslcerts \
  --cert=ca.pem --key=ca-key.pem \
  -n confluent
```

Keep both `ca.pem` and `ca-key.pem`. `ca.pem` is needed on the destination in Part 4. `ca-key.pem` is needed if you ever rebuild the source.

### 3.2 — Patch the Kafka CR to add the external listener and enable certs

The source `Kafka` CR in `confluent-platform-c3++.yaml` already has cluster linking enabled (`confluent.cluster.link.enable=true`), but the external listener and TLS needs to be applied. The apps domain is specific to your cluster and discoverable from the OpenShift ingress resource. 

```bash
CLUSTER_DOMAIN=$(oc get ingresses.config cluster -o jsonpath='{.spec.domain}')
echo "Using domain: $CLUSTER_DOMAIN"

oc patch kafka kafka -n confluent --type merge -p "
spec:
  listeners:
    external:
      externalAccess:
        type: route
        route:
          domain: ${CLUSTER_DOMAIN}
      tls:
        enabled: true
"

oc patch kafka kafka -n confluent --type merge -p '
spec:
  tls:
    autoGeneratedCerts: true
'
```

Optional — to bake this into the source's Kafka CR instead of patching at runbook time, add the `listeners.external` and `tls.autoGeneratedCerts` lines directly to the `Kafka` resource in a source-specific copy of `confluent-platform-c3++.yaml`. If you do, keep the destination's copy without those lines. The destination does not need an external listener.

### 3.3 — Wait for the rollout and confirm the routes

The operator rolls the brokers one at a time to pick up the new listener:

```bash
oc rollout status statefulset/kafka -n confluent
oc get routes -n confluent
```

You should see four Kafka routes plus the existing `controlcenter` route:

```
kafka-0           b0.apps.<domain>     ...   passthrough
kafka-1           b1.apps.<domain>     ...   passthrough
kafka-2           b2.apps.<domain>     ...   passthrough
kafka-bootstrap   kafka.apps.<domain>  ...   passthrough
```

### 3.4 — Note the values needed by the destination

```bash
# Bootstrap route host — used as the ClusterLink bootstrapEndpoint (append :443)
oc get route kafka-bootstrap -n confluent -o jsonpath='{.spec.host}{"\n"}'

# Source cluster ID — required in the ClusterLink CR
oc exec -n confluent kafka-0 -c kafka -- \
  kafka-cluster cluster-id --bootstrap-server localhost:9071
```

Record both the route host and the cluster ID.

---

## Part 4 — Establish the Cluster Link

All steps in this section run on the **destination (LinuxONE)** cluster. Confirm with `oc whoami --show-server` before starting.

### 4.1 — Copy the source CA cert to the destination

The destination's Kafka must trust the certificate the source's brokers present. Copy `ca.pem` (generated in Part 3.1) to the machine you run `oc` from for the destination, then:

```bash
oc create secret generic source-ca-cert \
  --from-file=ca.crt=ca.pem \
  -n confluent
```

Only the CA public cert (`ca.pem`) goes to the destination.

### 4.2 — Create the KafkaRestClass

`kafkarestclass.yaml` defines a `KafkaRestClass` named `default`. A `KafkaRestClass` tells CFK how to reach a Kafka cluster's admin REST API; the `ClusterLink` CR references it as the handle for the local (destination) Kafka. CFK does not always auto-create one, so apply it explicitly:

```bash
oc apply -f kafkarestclass.yaml
oc get kafkarestclass -n confluent
```

### 4.3 — Update and apply the ClusterLink CR

`clusterlink.yaml` needs two values filled in from Part 3.4 — the source bootstrap route host and the source cluster ID:

```yaml
spec:
  sourceKafkaCluster:
    bootstrapEndpoint: <source-bootstrap-host>:443    # note the :443 is required
    clusterID: <source-cluster-id>
```

Two settings in the file are required and must not be removed:

- `sourceKafkaCluster.clusterID` — required unless you also configure a source-side `KafkaRestClass`. Including the cluster ID is the simpler path.
- `configs.ssl.endpoint.identification.algorithm: ""` — disables TLS **hostname** verification. CFK's auto-generated broker certs do not include the external Route hostnames as Subject Alternative Names, so without this the link fails with `No subject alternative DNS name matching ... found`. TLS encryption and CA chain validation still apply; only the hostname check is disabled. This is acceptable for a lab. For production, issue broker certs with the Route hostnames as SANs (e.g. via cert-manager) and remove this setting.

(Overall, it would be a good idea to use Cert Manager for this setup)

Apply the clusterLink YAML:

```bash
oc apply -f clusterlink.yaml
```

### 4.4 — Verify the link

Give the operator a few seconds, then:

```bash
oc describe clusterlink source-link -n confluent | tail -30
```

A healthy link shows:

```
State:                    CREATED
Source Kafka Cluster ID:  <matches the source>
Mirror Topics:
  elastic-0:
    Status:               ACTIVE
```

**Expected noise during creation:** the operator logs may show an `error creating ClusterLink ... Timed out waiting for a node assignment. Call: listNodes (408)` on the first attempt, and `Replica status is temporarily unavailable. (500)` for the mirror topic. These are transient — the source brokers take a moment to become reachable for the admin protocol, and the next reconciliation succeeds. Do not react to the operator log stream. Trust `oc describe clusterlink`: `State: CREATED` plus mirror topic `Status: ACTIVE` is success regardless of what scrolled by during setup.

### 4.5 — Confirm data is flowing

Check the mirror lag on the destination:

```bash
oc exec -n confluent kafka-0 -c kafka -- \
  kafka-mirrors --bootstrap-server localhost:9071 \
  --describe --topics elastic-0
```

A caught-up mirror shows, per partition, `Lag: 0` and `LocalLogEndOffset` equal to `LastFetchSourceHighWatermark`, with a small `TimeSinceLastFetchMs`. During initial sync the lag will be non-zero and should decrease over successive runs.

Finally, open the destination's Control Center, find the `controlcenter` route, open **Topics**, and confirm `elastic-0` is present with messages. After a short amount of time, you should notice that the number messages in the source topic and the destination mirror topic will be the same.

![destination-mirror-topic](images/destination-mirror-topic.png)

---

## Next Steps

This runbook covers building the LinuxONE target and proving the replication link works. The remaining migration phases including moving applications and retiring the x86 cluster are application-specific, but conceptually they follow the same pattern.

**Cutting applications over.** With the mirror topic continuously catching up on LinuxONE, consumers can be pointed at the LinuxONE cluster first, since they only need to read. Once producers are paused on x86 and the mirror has fully caught up, the mirror topic is promoted to a regular writable topic on LinuxONE, and producers resume against the LinuxONE bootstrap endpoint.

**Retiring x86.** Once all topics have been promoted and applications are running cleanly against LinuxONE, the x86 cluster has no live role. It can be decommissioned entirely or repurposed for other workloads.

---

## Troubleshooting reference

| Symptom | Cause | Fix |
|---|---|---|
| Operator loops on `Secret "ca-pair-sslcerts" not found` | `autoGeneratedCerts: true` set but no CA secret | Create `ca-pair-sslcerts` (Part 3.1) before patching |
| Operator loops on `missing value for key listener.name.external.ssl.keystore.location` | External listener TLS enabled but no usable cert source | Ensure `tls.autoGeneratedCerts: true` is set and the CA secret exists; remove any leftover `secretRef` on the external listener |
| `apply failed: nodeport, ingress, route, and static should not be set ... with loadBalancer type` | Multiple `externalAccess` type blocks on the listener | Keep only the `route` block under `externalAccess`; remove others |
| ClusterLink: `No subject alternative DNS name matching ... found` | Broker cert lacks the Route hostnames as SANs | Keep `ssl.endpoint.identification.algorithm: ""` in the ClusterLink `configs` |
| ClusterLink: `Path does not chain with any of the trust anchors` | `source-ca-cert` on the destination does not match the CA that signed the source's current broker cert | Re-extract the CA from the source and recreate `source-ca-cert` on the destination |
| `Timed out waiting for a node assignment. listNodes (408)` on first creation | Transient — source brokers not yet reachable for the admin protocol | Ignore; the next reconcile succeeds. Confirm with `oc describe clusterlink` |
| New pods stuck `forbidden: unable to validate against any security context constraint` | CFK pods / sample producer use the `default` service account, which lacks `anyuid` | `oc adm policy add-scc-to-user anyuid -z default -n confluent` |

## Notes 

- **Production hardening not covered here:** this runbook produces a working lab setup. For production, issue broker certs with proper SANs (cert-manager), consider authentication on the listeners, and review the `acl.sync` / `consumer.offset.sync` settings, which are disabled here for simplicity.