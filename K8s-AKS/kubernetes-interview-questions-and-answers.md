# Kubernetes Interview Questions and Answers

> **Goal:** Simple, interview-friendly Kubernetes explanations from beginner to advanced level.
>
> **How to study:** Read the short answer, understand the example, and practise explaining it in your own words. Commands are examples; check your cluster's Kubernetes version and policies before production use.

## Table of contents

1. [1. Kubernetes fundamentals](#1.-kubernetes-fundamentals)
2. [2. Workloads, configuration, and storage](#2.-workloads-configuration-and-storage)
3. [3. Scheduling, resources, and cluster operations](#3.-scheduling-resources-and-cluster-operations)
4. [4. Networking and traffic](#4.-networking-and-traffic)
5. [5. Security and identity](#5.-security-and-identity)
6. [6. Observability, GitOps, Helm, and backup](#6.-observability-gitops-helm-and-backup)
7. [7. Internals and advanced concepts](#7.-internals-and-advanced-concepts)
8. [8. Troubleshooting and scenario-based questions](#8.-troubleshooting-and-scenario-based-questions)
9. [9. Architecture and design questions](#9.-architecture-and-design-questions)

---

# 1. 1. Kubernetes fundamentals

## What is Kubernetes and what problem does it solve?

Kubernetes (K8s) is an open-source container orchestration platform. It automates deploying, scaling, networking, and managing containers across multiple machines. It helps keep the desired number of application instances running, replaces failed Pods, distributes traffic, and supports controlled updates. Docker packages/runs containers; Kubernetes manages them across a cluster.

## What are the main components of the Kubernetes control plane?

- **kube-apiserver:** Front door/API for the cluster.
- **etcd:** Consistent key-value database storing cluster state.
- **kube-scheduler:** Selects a node for unscheduled Pods.
- **kube-controller-manager:** Runs controllers that reconcile actual state with desired state.
- **cloud-controller-manager:** Integrates with cloud services when used.

## What components run on every worker node?

Common components are **kubelet** (ensures assigned Pods are running), a **container runtime** such as containerd or CRI-O, and commonly **kube-proxy** (implements Service traffic rules). A CNI plugin configures Pod networking. Some CNI/eBPF implementations replace kube-proxy.

## What is a Pod? Can a Pod have more than 1 container?

A Pod is Kubernetes' smallest deployable unit. It contains one or more containers scheduled together. Containers in a Pod share the Pod network namespace/IP (so they can use localhost) and can share volumes. Most Pods have one application container; sidecars are a common multi-container use.

## What is the difference between labels and annotations?

**Labels** are key-value metadata used to identify and select objects (for example `app: payments`). **Annotations** store descriptive metadata such as owner, build details, or documentation links; selectors do not use annotations.

## What is a ConfigMap and how can Pods consume it?

A ConfigMap stores non-sensitive configuration separately from an image. Pods can consume it as environment variables, mounted files, or command arguments. Mounted files update eventually after a ConfigMap change, but the application may need to reread them. Environment variables in an existing process do not update automatically.

## What is a Secret and is it secure by default?

A Secret stores sensitive values such as passwords and tokens. Secret values in YAML are base64-encoded, not encrypted by base64. Configure encryption at rest for etcd, least-privilege RBAC, careful access, rotation, and ideally an external secret manager. Never commit real secrets to Git.

## What are the most commonly used kubectl commands for troubleshooting?

```bash
kubectl get pods -A
kubectl get nodes -o wide
kubectl describe pod POD -n NS
kubectl logs POD -n NS
kubectl logs POD --previous -n NS
kubectl get events -n NS --sort-by=.lastTimestamp
kubectl exec -it POD -n NS -- sh
kubectl top nodes
kubectl top pods -A
kubectl get pod POD -o yaml -n NS
```
`top` requires Metrics Server or a compatible metrics API.

## What is the difference between imperative and declarative management?

**Imperative** means issuing a direct command, such as `kubectl create deployment web --image=nginx`. **Declarative** means describing desired state in YAML and applying it with `kubectl apply -f deployment.yaml`. Declarative files are easier to review, version-control, and repeatedly reconcile.

## What is an Ingress?

Ingress is an API resource describing HTTP/HTTPS routing from outside the cluster to Services, commonly by hostname or path. An **Ingress controller** is required to implement it; creating the resource alone does not expose an application. Gateway API is a newer, more expressive option.

## What are the four top-level fields required in almost every Kubernetes manifest?

`apiVersion` identifies the API version; `kind` identifies the resource type; `metadata` contains name/namespace/labels; `spec` describes desired configuration. Some resource schemas differ, but these are the common fields.

## What is etcd and why is it critical?

etcd is Kubernetes' consistent key-value store and source of truth for cluster state. The API server stores and retrieves objects through it. If etcd is unhealthy, cluster reads/writes and control-plane operations can become slow or unavailable. Backups, low-latency storage, quorum, and security are critical.

## What does the kube-scheduler do?

It watches for Pods without a node, filters out nodes that cannot run them, scores feasible nodes, and selects one. The kubelet on the chosen node then works to start the Pod.

## What do kubelet and kube-proxy do?

**kubelet** runs on each node and works with the runtime to keep assigned Pods running. **kube-proxy** implements Service forwarding rules, traditionally with iptables or IPVS. Some clusters use eBPF networking instead.

## What are the phases of a Pod's lifecycle?

Pod phases are **Pending**, **Running**, **Succeeded**, **Failed**, and **Unknown**. `CrashLoopBackOff` is a container waiting/restart condition, not a Pod phase.

## What are init containers?

Init containers run before application containers, in order; each must complete successfully before the next starts. They are useful for setup, preparing files, or waiting for a dependency. Traditional init containers complete; sidecars keep running alongside the app.

## How can you control which nodes a Pod runs on (nodeSelector)?

Label a node with `kubectl label node worker-1 disktype=ssd`, then add `spec.nodeSelector: {disktype: ssd}` to the Pod template. If no node matches, the Pod stays Pending. Node affinity supports more expressive rules.

# 2. 2. Workloads, configuration, and storage

## What is a StatefulSet and how does it differ from a Deployment?

A Deployment is normally for interchangeable stateless Pods. A StatefulSet provides stable ordinal identities, predictable names, and commonly per-Pod persistent storage (via `volumeClaimTemplates`). It is useful for databases or clustered systems. StatefulSet alone does not make an application highly available.

## What is a DaemonSet and when would you use one?

A DaemonSet ensures a Pod runs on every eligible node or a selected subset. Typical uses are log collectors, monitoring agents, storage agents, and networking/security agents. New eligible nodes get the Pod automatically.

## What are Jobs and CronJobs?

A **Job** runs Pods until a task completes successfully. A **CronJob** creates Jobs on a time schedule. Use them for backups, reports, batch processing, and cleanup. Design jobs to tolerate retries or duplicate execution; schedules are not exactly-once guarantees.

## What is the difference between liveness, readiness and startup probes?

- **Startup:** Has the application finished starting? It delays liveness/readiness checks until startup succeeds.
- **Liveness:** Is it stuck and should it be restarted?
- **Readiness:** Can it receive traffic? Failure removes it from ready Service endpoints.
Avoid liveness checks that restart an app for temporary dependency failures.

## What are resource requests and limits?

**Requests** are used for scheduling and resource accounting. **Limits** cap usage where enforceable. CPU limits cause throttling; memory limits can cause OOM kills. Example: `requests: {cpu: 250m, memory: 256Mi}` and `limits: {cpu: '1', memory: 512Mi}`. Set them from measured usage.

## How do rolling updates and rollbacks work in a Deployment?

A Deployment creates a new ReplicaSet and gradually scales it up while scaling the old one down, controlled by `maxSurge` and `maxUnavailable`. Use `kubectl rollout status deployment/web`, `kubectl rollout history deployment/web`, and `kubectl rollout undo deployment/web`. Rollback does not reverse database migrations or external side effects.

## What are Kubernetes volumes and what is an emptyDir?

A volume provides storage to Pod containers. `emptyDir` is created when the Pod is assigned to a node; containers in that Pod can share it. It survives a container restart but is deleted when the Pod is removed. Use it for temporary files/cache, not durable data.

## Explain PersistentVolume (PV), PersistentVolumeClaim (PVC) and StorageClass.

A **PV** is a cluster storage resource. A **PVC** is a workload's request for storage. A **StorageClass** describes a storage class and provisioner for dynamic volume creation. A PVC binds to a suitable PV, or a provisioner creates one.

## What is a hostPath volume and why is it risky?

`hostPath` mounts a path from the worker node into a Pod. It can expose sensitive host files, ties the Pod to node-local data, and can grant dangerous access. Use only for justified node-level agents; prefer PVCs for application data.

## How do volume expansion and snapshots work?

If the StorageClass and CSI driver support expansion, increase the PVC requested capacity; the storage driver expands the disk and possibly the filesystem. CSI snapshots use `VolumeSnapshot` resources. Check driver support and application consistency; test restores. A snapshot is not a full backup strategy.

## How do volume attach, mount and detach work, and why do volumes get stuck?

For CSI storage, Kubernetes selects a node, attaches the disk if required, then kubelet/CSI node plugin mounts it for the Pod. On removal, it unmounts and detaches safely. Stuck volumes can result from dead nodes, active mounts, CSI errors, cloud API delays, or access-mode conflicts. Inspect Pod/PVC/PV events, `VolumeAttachment`, CSI logs, and cloud attachment state. Never force detach while the old node may still write.

### Example: a simple PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard
```

# 3. 3. Scheduling, resources, and cluster operations

## What are taints and tolerations?

A taint repels Pods that do not tolerate it. A matching toleration allows placement but does not guarantee it. Effects include `NoSchedule`, `PreferNoSchedule`, and `NoExecute` (which can evict existing Pods). Example: `kubectl taint nodes worker-1 dedicated=gpu:NoSchedule`.

## Explain node affinity, pod affinity and pod anti-affinity.

**Node affinity** selects nodes by node labels. **Pod affinity** places Pods near matching Pods within a topology (node/zone). **Pod anti-affinity** prefers or requires separation. Required rules can make a Pod unschedulable; preferred rules influence scoring.

## What are topologySpreadConstraints and why prefer them over anti-affinity?

They distribute matching Pods across topology domains such as nodes or zones. Key fields include `maxSkew`, `topologyKey`, `whenUnsatisfiable`, and `labelSelector`. They express balanced spreading more directly than hard anti-affinity, which can make scheduling impossible when capacity is limited.

## What is the Horizontal Pod Autoscaler (HPA)?

HPA adjusts a workload's replica count using CPU, memory, or custom/external metrics. Resource-based scaling needs resource requests. `kubectl autoscale deployment web --cpu-percent=60 --min=2 --max=10`. HPA scales Pods, not worker nodes; node autoscaling is separate.

## What is a container runtime and what is the CRI?

A container runtime runs containers, for example containerd or CRI-O. The Container Runtime Interface (CRI) is the API kubelet uses to communicate with a runtime. `runc` is a low-level OCI runtime used by higher-level runtimes.

## What is the difference between a control plane node and a worker node?

Control plane nodes run cluster management components such as API server, scheduler, controller manager, and sometimes etcd. Worker nodes run application Pods plus kubelet, runtime, and networking components. Managed services operate much of the control plane for you.

## What tools can you use to run Kubernetes locally or bootstrap a cluster?

Local: **minikube**, **kind**, **k3d**, or Docker Desktop Kubernetes. Self-managed bootstrap: **kubeadm**. Production managed options include EKS, GKE, and AKS. Choose based on learning, CI testing, or production requirements.

## How do you pull images from a private registry?

Create a `docker-registry` Secret with `kubectl create secret docker-registry regcred ...`, then reference it under Pod `imagePullSecrets`. Prefer short-lived credentials or cloud identity integration. Do not commit registry passwords to Git.

## How do you pass environment variables to a container, and what is the Downward API?

Use `env`, `envFrom`, ConfigMap references, or Secret references. The Downward API exposes Pod/container metadata such as Pod name, namespace, labels, annotations, and resource values using `fieldRef` or `resourceFieldRef`.

## How can you check what a user or ServiceAccount is allowed to do?

Use `kubectl auth can-i get pods -n production` or `kubectl auth can-i --list -n production`. With permission to impersonate, add `--as=system:serviceaccount:production:app-sa`. Inspect Roles, RoleBindings, ClusterRoles, and ClusterRoleBindings.

## What happens when a node fails? Explain node lifecycle, taints and eviction timing.

The control plane stops receiving heartbeats; the Node Ready condition can become Unknown/False. Kubernetes adds unreachable/not-ready taints. After toleration and controller timing, Pods can be evicted and replacement Pods created elsewhere. Exact timing depends on settings and distribution. Stateful storage can delay recovery.

## What are the key differences between managed Kubernetes offerings (EKS, GKE, AKS)?

EKS integrates with AWS IAM, VPC, load balancers, and storage; GKE with Google Cloud IAM, networking, and storage; AKS with Azure identity, networking, and storage. Compare upgrades, node options, CNI/IP model, identity, storage, support, availability, and cost. Kubernetes APIs are similar; cloud integrations differ.

### Example: resource requests and limits

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: '1'
    memory: 512Mi
```

# 4. 4. Networking and traffic

## What is CNI and what is the Kubernetes networking model?

CNI means Container Network Interface. Plugins configure Pod networking. The Kubernetes model expects each Pod to have an IP and Pods to communicate across nodes without address translation in the basic model. Plugins such as Calico and Cilium implement routing, policy, and sometimes Service load balancing.

## How does DNS work inside a Kubernetes cluster?

CoreDNS commonly serves cluster DNS. Pods query the cluster DNS Service. A Service name such as `api.team.svc.cluster.local` resolves to its ClusterIP; headless Services can resolve to Pod IPs. Check CoreDNS Pods/logs, Pod `/etc/resolv.conf`, NetworkPolicies, and upstream resolvers.

## What is the difference between kube-proxy iptables mode and IPVS mode?

iptables mode programs firewall/NAT rules for Services. IPVS uses Linux IP Virtual Server for load balancing and can handle large Service sets efficiently in some environments. Performance depends on workload and kernel; some clusters replace kube-proxy with eBPF.

## What does externalTrafficPolicy: Local do?

For NodePort/LoadBalancer traffic, `Local` sends traffic only to endpoints on the receiving node and can preserve client source IP. Nodes without local ready endpoints may not serve traffic, and distribution can be uneven. `Cluster` can forward to endpoints on other nodes and may SNAT.

## How does TLS termination work with Ingress and cert-manager?

TLS termination decrypts HTTPS at the Ingress controller/gateway, which forwards to a Service. cert-manager automates certificate issue/renewal through issuers such as ACME or an internal CA. The Ingress references a TLS Secret. Decide whether backend traffic also needs encryption.

## What is the Gateway API and how does it improve on Ingress?

Gateway API is a more expressive Kubernetes traffic-routing API with resources such as GatewayClass, Gateway, and HTTPRoute. It separates infrastructure and application routing roles more clearly and supports richer routing. A compatible controller is still required.

## What problems does a service mesh solve and what is its cost?

A mesh can provide service-to-service mTLS, workload identity, traffic routing, retries/timeouts, telemetry, and policy. Costs include extra CPU/memory, latency, components to upgrade, and more complex troubleshooting. Adopt it when benefits justify operational overhead.

## How do topology-aware routing and traffic distribution reduce cross-zone costs?

They prefer routing to endpoints in the same zone, reducing latency and cross-zone transfer. Spread replicas across zones, ensure enough local endpoints, and understand CNI/load-balancer support. It is a preference, not a guarantee; preserve failover paths.

# 5. 5. Security and identity

## How do OPA Gatekeeper and Kyverno enforce policy?

Both enforce admission policies. Gatekeeper uses Open Policy Agent/Rego; Kyverno uses Kubernetes-style YAML policies to validate, mutate, and generate resources. Policies can require non-root, resource limits, approved registries, or labels. Test in audit/warn mode before enforcing.

## What authentication methods does Kubernetes support, and how is OIDC used?

Authentication can use client certificates, bearer tokens, ServiceAccount tokens, and external identity providers depending on configuration. OIDC lets the API server validate identity tokens from an issuer; claims/groups can feed authorization such as RBAC. Authentication asks who you are; authorization asks what you can do.

## How do service meshes implement mTLS and workload identity (SPIFFE/SPIRE)?

SPIFFE defines workload identity; SPIRE attests workloads and issues short-lived identities/certificates. A mesh uses those identities to establish mutual TLS, encrypt traffic, authenticate both services, and apply identity-based authorization. Plan trust domains, attestation, and certificate rotation.

# 6. 6. Observability, GitOps, Helm, and backup

## How should logging be architected in Kubernetes?

Applications write structured logs to stdout/stderr. A node-level agent (often DaemonSet) collects runtime logs and ships them to a central store such as Loki or OpenSearch. Add retention, access control, redaction, and cost limits. Kubernetes Events need separate collection.

## How do you monitor a Kubernetes cluster with Prometheus?

Prometheus scrapes metrics; kube-state-metrics exposes object state; Node Exporter exposes host metrics; kubelet/cAdvisor expose container metrics; Alertmanager routes alerts; Grafana visualizes. Monitor the monitoring stack too. kube-prometheus-stack is a common deployment option.

## Which metrics and alerts matter for Kubernetes workloads?

Track available/desired replicas, restarts, CPU/memory, throttling, working set, OOMs, request rate/errors/latency, queue depth, PVC capacity, HPA state, Node Ready, pressure, Pending Pods, API latency, etcd health, DNS errors, and network drops. Alert on actionable user impact/SLOs.

## What is GitOps and how do Argo CD and Flux implement it?

GitOps treats Git as desired-state source. Changes are reviewed/merged; Argo CD or Flux detects them and reconciles the cluster. Argo CD is application-centric with a UI; Flux uses controllers for sources, Kustomize, Helm, and reconciliation. Protect repositories and deployment credentials.

## What is Helm and why is it used?

Helm is a Kubernetes package manager. A chart contains reusable templates and values. It supports install, upgrade, rollback, and uninstall. Commands include `helm install`, `helm upgrade`, `helm history`, and `helm rollback`. Review rendered manifests before production.

## Explain Helm templating, hooks and release lifecycle in more depth.

Templates render Kubernetes YAML using chart values and release metadata. Use `helm template`, `helm lint`, and dry-run to inspect output. Hooks run resources at lifecycle points such as pre-install or post-upgrade; failed hooks can block releases. Helm tracks revisions for install/upgrade/rollback/uninstall, but rollback does not undo external effects such as DB migrations.

## How do you back up and restore etcd?

Use `etcdctl snapshot save` with the correct endpoints and TLS credentials; validate with `etcdctl snapshot status`. Store encrypted snapshots off-cluster and test restore in isolation. Restore is a controlled cluster recovery procedure requiring correct member/data-directory configuration; never restore one member casually into a live cluster.

## How do you perform backup and disaster recovery with Velero?

Velero backs up Kubernetes API resources and, with compatible plugins, persistent volume data. Configure object storage, CSI snapshots or file-level backup, schedules, least-privilege credentials, and off-cluster copies. Test restore into another cluster. Use application-native DB backups too; define RPO/RTO.

# 7. 7. Internals and advanced concepts

## Describe the lifecycle of a request through the Kubernetes API server.

A client sends HTTPS. The API server authenticates, authorizes, runs admission (mutating/validating webhooks and plugins), validates and processes the object, and persists writes to etcd. It responds; controllers watch changes and reconcile. Reads and watches do not all write to etcd.

## How does etcd work internally (Raft, MVCC, compaction, defragmentation, quota)?

**Raft** provides consensus and quorum. **MVCC** keeps key revisions and supports watches. **Compaction** removes old revisions. **Defragmentation** reclaims unused backend-file space after compaction. **Quota** limits DB size; exceeding it can block writes. Monitor health, leader changes, latency, disk, network, and DB size.

## Walk through everything that happens from kubectl apply -f deployment.yaml to a running container.

kubectl parses YAML and sends an API request. The API server authenticates/authorizes, admits/validates, and stores the Deployment in etcd. Deployment controller creates a ReplicaSet; ReplicaSet controller creates Pods. Scheduler selects nodes. Kubelet asks runtime via CRI to create sandbox, pull image, configure networking via CNI, mount volumes via CSI, run init containers, then app containers. Probes and status updates determine readiness. Apply success does not mean the app is ready.

## How does the scheduler work internally (queues, scheduling vs binding cycle, scoring at scale)?

Pods enter scheduling queues with priority/backoff. Plugins run filtering to remove unsuitable nodes, then scoring ranks feasible nodes. Optional reserve/permit/pre-bind stages run before binding records the node in the API. Scale depends on node/Pod count, plugin cost, API latency, and constraints. Monitor scheduling latency and FailedScheduling events.

## What causes intermittent 5-second DNS delays and conntrack problems, and how do you fix them?

Causes include `ndots` search expansion, slow CoreDNS/upstream, UDP loss, conntrack exhaustion, node pressure, or retry storms. Check Pod resolv.conf, CoreDNS logs/metrics, query latency, packet captures, `conntrack -S`, and `nstat`. Tune CoreDNS, upstream resolvers, search/ndots only when justified, lookup volume, and conntrack capacity after measuring.

## How do IP address exhaustion and per-node Pod limits arise (for example with AWS VPC CNI)?

Some CNIs allocate Pod IPs from VPC subnets/ENIs. Exhaustion occurs when subnet free IPs, ENI/IP quotas, per-node Pod limits, or warm pools are insufficient. Check CNI logs, node capacity, subnet free IPs, instance limits, and cloud quotas. Options include larger/additional subnets, prefix delegation, CNI pool tuning, or different node sizing.

## How is container memory measured and why does working set matter for OOM kills and eviction?

Memory metrics include anonymous memory, file cache, shared/kernel memory; tools report different totals. Working set estimates less-reclaimable usage (often total minus inactive file cache), useful for pressure analysis but not identical to cgroup OOM accounting. Compare working set with cgroup `memory.current`, `memory.max`, `memory.events`, Pod limits, and node pressure.

## How does image garbage collection and disk pressure interact?

Kubelet garbage-collects unused images/containers as disk usage rises. Disk pressure can taint a node and cause scheduling avoidance or Pod eviction. Check bytes and inodes, image layers, logs, writable layers, and ephemeral storage. Set requests/limits, rotate logs, size disks, and alert early.

## How do you reduce Pod startup time and image pull latency?

Use smaller images, nearby registry/cache, shared layers, pre-pulling where useful, efficient init containers, realistic probes, enough node CPU/disk/IP capacity, and application startup optimization. Measure scheduling, pulling, volume mount, init, and app startup separately. Lazy pulling needs compatible snapshotter/registry support.

## What are Kubernetes scalability limits and how do you design for scale?

There is no universal limit: it depends on version, distribution, etcd, API load, CNI, cloud quotas, and workload patterns. Follow provider scale guidance; control API object/watch churn, etcd latency, metric cardinality, IP allocation, Pod density, and controller load. Consider multiple clusters for isolation/blast-radius needs.

## How does etcd disk and network latency affect cluster stability and how do you diagnose it?

etcd commits need quorum. Slow disk fsync or member network delays commits, slows API requests, and can trigger leader changes. Check endpoint health/status, commit/apply latency, disk latency, network loss/latency, CPU, and DB size. Use reliable low-latency disks/network and tested backups.

## Which kernel and node limits commonly break Kubernetes workloads (inotify, file descriptors, PIDs, sysctls)?

Common limits: open file descriptors/sockets (`ulimit -n`), process/thread PIDs, inotify watches, kernel sysctls, memory, and conntrack. Inspect `/proc`, `sysctl`, cgroups, kubelet and kernel logs. Change node limits through managed configuration, test impact, and remember unsafe sysctls need explicit support/configuration.

# 8. 8. Troubleshooting and scenario-based questions

## A Pod is in ImagePullBackOff. How do you troubleshoot it?

Run `kubectl describe pod`. Check Events for bad image/tag, missing private-registry credentials, registry outage/rate limit, DNS/TLS/network/firewall issue, or incompatible architecture. Verify image reference, imagePullSecrets, ServiceAccount, and node-to-registry connectivity.

## A Pod is in CrashLoopBackOff. What do you check?

Check `kubectl logs`, `kubectl logs --previous`, and `kubectl describe pod`. Investigate startup exception, command/args, missing ConfigMap/Secret, dependency, permissions/mount, probe failure, OOM, exit code, and port binding. CrashLoopBackOff is backoff between repeated container exits.

## Why might a Pod be stuck in Pending?

Possible reasons: insufficient requested resources, taints, node selector/affinity, topology rules, PVC/volume topology, IP or Pod-count limit, quota/admission, extended resources, hostPort conflict, or unavailable nodes. `kubectl describe pod` and FailedScheduling Events usually reveal the reason.

## What does OOMKilled mean and how do you fix it?

The kernel killed a container process due to memory pressure, commonly exceeding its cgroup limit. Check Pod events/status, `kubectl top`, cgroup counters, and app memory. Fix leaks or sizing; for Java include native memory, stacks, direct buffers and metaspace, not just heap. Avoid blindly raising limits.

## Why does a Namespace or Pod get stuck in Terminating and how do you resolve it?

Common causes: finalizers awaiting cleanup, unreachable node, volume still mounted/attached, broken controller, or API discovery/admission issue. Inspect object YAML/finalizers, events, APIService, CSI resources and controller logs. Fix the cause; manually removing finalizers is last resort because external resources may be orphaned.

## A node is NotReady. How do you investigate?

Describe the node and check conditions/events. Verify node reachability, kubelet/container runtime status and logs, CPU/memory/disk/inodes/PIDs, CNI health, routes, certificates, time sync, and API connectivity. Use SSH/cloud console. Cordon and replace only after assessing workload/storage impact.

## How do you debug Pod-to-Pod or Pod-to-Service connectivity problems?

Check Pod IPs, Service selectors, EndpointSlices, DNS, and NetworkPolicies. Test Pod IP then ClusterIP then DNS. If Pod IP works but Service IP fails, inspect kube-proxy/eBPF Service rules. Check CNI, routes, firewall, MTU, node drops, and packet captures.

## A failing admission webhook has made the cluster unable to create or update Pods. How do you recover and prevent it?

Identify the webhook configuration and inspect its Service/endpoints, Pods, logs, TLS certificate, DNS and timeout. Restore it if possible. If not, use an approved audited break-glass process to temporarily adjust the failing webhook/failure policy, then restore enforcement. Prevent with replicas across zones, narrow rules, realistic timeouts, monitoring, cert-rotation tests, and documented recovery.

## etcd is growing large and the API server is slow. What could be the cause and what do you do?

Causes include object churn, many Events, oversized ConfigMaps/Secrets, CRDs, un-compacted revisions, fragmentation, slow disk, or heavy watches/LISTs. Check etcd DB size/health, API latency, object counts and controller behaviour. Compact old revisions and defragment using supported procedures after backups. Never delete etcd files manually.

## Why can a manifest-applied replicas field fight with an HPA, and how does surge capacity interact?

A GitOps/apply loop may repeatedly set `spec.replicas` while HPA changes it from metrics. Let HPA own replicas or configure GitOps to ignore/omit that field. Rolling-update `maxSurge` creates extra Pods temporarily; they still need CPU, memory, IPs, volumes and quota, so insufficient headroom can stall rollout.

## A Pod is Pending although the cluster shows plenty of free CPU and memory. What else might block scheduling?

Free aggregate resources are not enough: each node must fit the Pod's requests. Also check taints, selectors/affinity, anti-affinity/topology, PVC zone/access constraints, per-node Pod/IP limit, host ports, GPUs/extended resources, quotas, cordoned nodes and admission. Read FailedScheduling events.

## A node died with StatefulSet Pods using RWO volumes. Why won't they reschedule quickly and how do you speed recovery?

The storage provider may still consider the volume attached to the failed node. Confirm the node is truly fenced/off, inspect PVC/PV/VolumeAttachment, CSI logs and cloud attachment. Follow safe detach/reattach procedure, then validate app recovery. Improve with tested fencing, CSI design, multi-zone planning and app replication. Never attach a single-writer disk while old node may still write.

## How do you debug network issues with tcpdump, routing tables and conntrack across Pods and nodes?

Map source/destination IP, node, port and protocol. Inspect `ip addr`, `ip route`, `ip rule`; capture with `tcpdump -ni any host IP` or `port 53`; inspect `conntrack -S`, `nstat`, and `ip -s link`. Compare captures at source/destination to find where packets disappear. Check CNI, NetworkPolicy, NAT, MTU and firewall. Capture narrowly because traffic may contain secrets.

## A Service shows high p99 latency only in Kubernetes. How do you find the cause?

Compare same build/traffic outside cluster. Use traces to locate slow spans. Check CPU throttling, memory pressure, DNS, CNI/MTU, cross-zone traffic, Service routing, sidecars, node contention, storage I/O, connection pools, retries/timeouts and autoscaling delays. Correlate p99 with node/Pod metrics.

## A Java service in a container keeps getting OOMKilled even though heap size looks fine. Why?

Heap is only part of process memory. Include metaspace, thread stacks, direct buffers, JIT/code cache, JNI/native allocations, mapped files and libraries. Compare cgroup memory with JVM heap; use Native Memory Tracking and thread metrics. Leave container headroom and tune JVM container-aware sizing.

## A Pod only crash-loops when scheduled on one particular node. How do you investigate?

Compare node kernel/runtime, architecture, labels, disk/inodes, CNI/CSI, mount permissions, DNS/routes, time, resource pressure and kernel OOM logs. Test a diagnostic Pod there. If failure follows node, cordon it, gather evidence, then repair/replace through normal node management.

## kubectl commands and the API server are suddenly slow. How do you troubleshoot?

Check client network/DNS/VPN, API server latency/errors/saturation, etcd health/disk/quorum, admission webhooks, aggregated APIs, control-plane resources, expensive LIST/watch clients and noisy controllers/events. Use readiness/metrics and correlate API and etcd latency. Avoid repeated huge cluster-wide queries during the incident.

# 9. 9. Architecture and design questions

## How do you make Pods pick up ConfigMap or Secret changes?

Environment variables are fixed when the container starts, so restart/rollout Pods to pick up changes. Mounted ConfigMap/Secret volumes update eventually, but the application must reread files. Use a checksum annotation or a reloader controller to trigger rollouts when config changes.

## What are immutable ConfigMaps/Secrets and projected volumes? What is the subPath caveat?

Setting `immutable: true` prevents data changes and can reduce accidental mutation; create a new object for a change. Projected volumes combine sources such as Secret, ConfigMap, Downward API and ServiceAccount token into one directory. A volume mount using `subPath` does not receive automatic updates when the source ConfigMap/Secret changes; restart the Pod.

## How do ephemeral containers and kubectl debug help troubleshoot distroless Pods?

Distroless images may not contain a shell or debugging tools. `kubectl debug` can add an ephemeral container to a running Pod, often sharing its namespaces, or create a debug copy/node debug session. Use approved diagnostic images and RBAC. Ephemeral containers are for troubleshooting and cannot be configured like normal app containers.

## How do you optimize Kubernetes costs?

Right-size requests/limits from metrics, autoscale Pods/nodes, use suitable node pools and spot capacity for fault-tolerant jobs, reduce idle load balancers/disks, optimize storage/log retention, and allocate cost by namespace/team. Preserve availability and recovery headroom; don't cut replicas blindly.

## How would you design a highly available Kubernetes control plane?

For self-managed clusters, run multiple control-plane nodes across failure domains, put a reliable load balancer/VIP before API servers, use an odd etcd member count (commonly 3 or 5) on low-latency reliable storage/network, monitor components, and test backups/upgrades/certificate rotation. Managed services operate much of the control plane, but worker and workload HA remain your responsibility.

## Should you run databases on Kubernetes? What do you need to get right?

It can work with StatefulSets/operators, but requires reliable persistent storage, tested backups/restore, replication/failover, fencing, disruption/upgrade planning, monitoring and experienced on-call ownership. A managed database may reduce operational burden. Decide based on RPO/RTO and team capability.

## How do you perform backup and disaster recovery with Velero?

Use Velero to back up API resources and supported volume data via CSI snapshots or file-level backup. Store encrypted backups off-cluster, schedule them, use least privilege, and test restore to another cluster. Add database-native backups and document RPO/RTO; Velero does not replace etcd recovery.

# 10. Additional advanced interview questions

## How does image garbage collection and disk pressure interact?

Kubelet removes unused images/containers as disk use rises. Disk pressure can taint a node, prevent new scheduling and trigger Pod eviction. Check bytes, inodes, image layers, logs, writable layers and ephemeral storage. Set requests/limits, rotate logs, size disks and alert early.

## How do topology-aware routing and traffic distribution reduce cross-zone costs?

They prefer local-zone endpoints to reduce latency and cross-zone transfer. Spread replicas, ensure local endpoints, and understand CNI/load-balancer support. This is a preference, not a guarantee; preserve failover.

## How do service meshes implement mTLS and workload identity (SPIFFE/SPIRE)?

SPIFFE defines workload identity; SPIRE attests workloads and issues short-lived identity documents/certificates. A mesh uses them for mutual TLS, encryption, service authentication and identity-based authorization. Plan trust domains, attestation and certificate rotation.

## Official documentation and further reading

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [kubectl reference](https://kubernetes.io/docs/reference/kubectl/)
- [Kubernetes API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Kubernetes networking](https://kubernetes.io/docs/concepts/services-networking/)
- [Kubernetes storage](https://kubernetes.io/docs/concepts/storage/)
- [Kubernetes security](https://kubernetes.io/docs/concepts/security/)
- [Cluster administration](https://kubernetes.io/docs/tasks/administer-cluster/)
- [Prometheus](https://prometheus.io/docs/)
- [Helm](https://helm.sh/docs/)
- [Argo CD](https://argo-cd.readthedocs.io/)
- [Flux](https://fluxcd.io/flux/)
- [Velero](https://velero.io/docs/)

## Quick interview revision tips

1. Start with a one-sentence definition.
2. Explain the purpose before internal details.
3. Give a small example or command.
4. For troubleshooting, explain the order of investigation.
5. Distinguish Pod phase, container state, and Kubernetes object state.
6. Remember that controllers continuously reconcile desired state.
7. Do not assume every cluster uses the same CNI, CSI, runtime, or cloud integration.
8. Verify version-specific behaviour and test recovery procedures.

*Note: Kubernetes behaviour and feature availability vary by version, cloud provider, CNI, CSI driver, and distribution. Treat examples as learning material and validate them before production use.*