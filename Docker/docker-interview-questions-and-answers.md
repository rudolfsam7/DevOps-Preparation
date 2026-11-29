# Docker Interview Questions and Answers

> **Goal:** Simple, interview-friendly explanations of Docker from beginner to advanced level.  
> **How to use:** First understand the short answer, then practise saying it in your own words. Commands are examples for a Linux Docker host unless stated otherwise.

## Table of contents

- [1. Docker fundamentals](#1-docker-fundamentals)
- [2. Dockerfile and image basics](#2-dockerfile-and-image-basics)
- [3. Running containers and managing resources](#3-running-containers-and-managing-resources)
- [4. Storage and networking](#4-storage-and-networking)
- [5. Security, operations, and troubleshooting](#5-security-operations-and-troubleshooting)
- [6. Internals and advanced topics](#6-internals-and-advanced-topics)
- [7. Scenario-based interview questions](#7-scenario-based-interview-questions)
- [8. Capstone design question](#8-capstone-design-question)
- [9. Useful Docker commands for revision](#9-useful-docker-commands-for-revision)

---

# 1. Docker fundamentals

## 1. What is Docker, and what problem does it solve?

**Simple answer:** Docker is a platform used to package an application and the files, libraries, and settings it needs into a container. The container can then run consistently on different machines that support the same container environment.

**Problem it solves:** An application may work on a developer's laptop but fail on a test or production server because the environments are different. Docker reduces this problem by packaging the application and its dependencies together.

**Example:** A developer builds an application using a particular version of Python. Instead of asking every server to install the same Python version manually, the team builds a Docker image containing the required Python runtime and application.

**Interview line:** "Docker makes applications portable and helps us build, ship, and run them consistently."

## 2. What is the difference between a container and a virtual machine?

A **virtual machine (VM)** runs a complete guest operating system on virtual hardware. A **container** runs an isolated process using the host operating system's kernel.

| Virtual machine | Container |
|---|---|
| Includes a guest OS and its own kernel | Shares the host kernel |
| Usually heavier | Usually lightweight |
| Often takes longer to start | Usually starts quickly |
| Stronger hardware-level isolation boundary | Process-level isolation; isolation depends on kernel and configuration |
| Can run a different OS kernel from the host using a hypervisor | Must use a compatible host kernel |

**Easy way to remember:** A VM is like a complete house. A container is like a separate apartment using the building's shared infrastructure.

**Important:** Containers are not simply "small VMs." They use Linux namespaces and cgroups (or corresponding platform mechanisms) to isolate processes and control resources.

## 3. What is the difference between a Docker image and a container?

- **Image:** A read-only template containing application code, dependencies, and configuration.
- **Container:** A running or stopped instance created from an image. Docker adds a writable layer for container-specific changes.

**Example:**
```bash
docker pull nginx
docker run -d --name web1 -p 8080:80 nginx
```
Here, `nginx` is the image and `web1` is the container created from it.

One image can be used to create many containers. Removing a container does not automatically remove the image.

## 4. What is the difference between CMD and ENTRYPOINT?

Both define what runs when a container starts, but they have different purposes.

- **ENTRYPOINT** defines the main executable for the container.
- **CMD** provides default arguments to that executable, or provides the default command when no ENTRYPOINT is set.
- Runtime arguments supplied to `docker run` normally replace CMD. With an exec-form ENTRYPOINT, they are appended as arguments to ENTRYPOINT.

**Example:**
```dockerfile
FROM alpine
ENTRYPOINT ["echo"]
CMD ["Hello from Docker"]
```
Run:
```bash
docker run my-image
# Prints: Hello from Docker

docker run my-image "Hello interview"
# Prints: Hello interview
```

**Easy memory trick:** ENTRYPOINT = the program; CMD = its default arguments.

Prefer the JSON/exec form for predictable signal handling. A shell-form ENTRYPOINT runs through a shell and may not pass signals directly to the application.

## 5. What is the difference between COPY and ADD?

- **COPY** copies files or directories from the build context into the image.
- **ADD** can do that too, and has additional features such as extracting supported local tar archives and fetching remote URLs in supported cases.

**Best practice:** Use COPY for normal file copying because its behaviour is simple and clear. Use ADD only when you specifically need one of its extra features.

```dockerfile
COPY app.conf /etc/myapp/app.conf
```

## 6. What is a Docker registry and what is Docker Hub?

A **Docker registry** is a service that stores and distributes container images. A **repository** is a named collection of image versions (tags) within a registry.

**Docker Hub** is Docker's hosted public registry service. Teams can also use private registries such as cloud-provider registries or a self-hosted registry.

Examples:
```bash
docker pull nginx:latest
docker tag myapp:1.0 registry.example.com/team/myapp:1.0
docker push registry.example.com/team/myapp:1.0
```

## 7. What is the difference between RUN and CMD?

- **RUN** executes a command while the image is being built. Its result becomes part of an image layer.
- **CMD** defines the default command or arguments used when a container starts.

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y curl
CMD ["curl", "--version"]
```

`RUN` installs curl during the build. `CMD` runs curl when a container starts.

**Remember:** RUN = build time; CMD = container start time.

## 8. How do you limit CPU and memory for a container?

Use resource flags when creating the container.

```bash
docker run -d --name app \
  --memory=512m \
  --cpus=1.5 \
  nginx
```

- `--memory=512m` sets a memory limit.
- `--cpus=1.5` limits the container to roughly one and a half CPUs worth of runtime.
- You can also configure CPU shares/weight, CPU sets, and memory/swap behaviour.

Check usage:
```bash
docker stats
docker inspect app
```

Limits are enforced through Linux control groups (cgroups) when supported by the host kernel. A limit is not a reservation of that amount of memory or CPU.

## 9. What happens to data when a container is removed?

Data in the container's writable layer is normally removed with the container. Data stored in a named volume or bind mount normally remains.

| Where data is stored | What happens when container is removed? |
|---|---|
| Container writable layer | Removed with the container |
| Named volume | Normally remains until the volume is explicitly removed |
| Bind mount | Files remain at the host path |
| External storage | Depends on the external storage system |

Example:
```bash
docker run -d --name db \
  -v database_data:/var/lib/mysql \
  mysql:8
```

The named volume `database_data` is separate from the container lifecycle. Always back up important data; a volume is persistence, not automatically a backup.

## 10. How do Alpine, slim, and full base images differ?

- **Alpine:** Very small Linux image, based on musl libc and BusyBox. Small size is useful, but some applications or prebuilt binaries expect glibc and may need changes.
- **Slim:** A reduced version of a distribution image, usually keeping more familiar compatibility than Alpine while removing unnecessary packages.
- **Full:** Includes more tools, libraries, and utilities. It is convenient but usually larger.

**Interview answer:** Choose the smallest image that remains compatible, secure, supportable, and easy to debug. Smaller is not automatically better if it creates compatibility or maintenance problems.

---

# 2. Dockerfile and image basics

## 11. What is the LABEL instruction used for?

`LABEL` adds metadata to an image as key-value pairs. Teams use it for ownership, version, source repository, build details, and compliance information.

```dockerfile
LABEL org.opencontainers.image.title="payments-api" \
      org.opencontainers.image.version="1.2.0" \
      org.opencontainers.image.source="https://github.com/example/payments"
```

Labels describe an image; they do not enforce security or change how the application runs.

## 12. What does the VOLUME instruction do in a Dockerfile?

`VOLUME` declares a path intended for persistent or externally managed data.

```dockerfile
VOLUME ["/var/lib/myapp"]
```

When a container is created, Docker can provide a volume at that path if one is not explicitly mounted. The instruction does not itself define a backup policy or guarantee that data is stored on a particular external system.

In production, explicitly configure named volumes or bind mounts so the storage location and lifecycle are clear.

## 13. What is the difference between shell form and exec form?

**Shell form:**
```dockerfile
CMD python app.py
```
Docker runs it through a shell, typically `/bin/sh -c` on Linux.

**Exec form:**
```dockerfile
CMD ["python", "app.py"]
```
Docker starts the executable directly without an intermediate shell.

**Why exec form is usually preferred:** The application can become PID 1 and receive signals more directly. Shell form can make signal forwarding and argument handling less predictable.

Use shell form when you specifically need shell features such as pipes, variable expansion, or command chaining. Use exec form for normal application startup.

## 14. What is the difference between docker create, start, and run?

- `docker create` creates a container but does not start it.
- `docker start` starts an already-created container.
- `docker run` creates and starts a new container in one command.

```bash
docker create --name test nginx
docker start test
```

Equivalent common shortcut:
```bash
docker run -d --name test2 nginx
```

**Memory trick:** create = prepare; start = run the prepared container; run = create + start.

## 15. What is OCI (Open Container Initiative)?

OCI is an open industry project that defines standards for container images, runtimes, and distribution. Its goal is to make container tools interoperable rather than locking users into one vendor.

The main specifications include:
- **Image Specification:** How container images are structured.
- **Runtime Specification:** How a runtime should configure and run a container.
- **Distribution Specification:** How images are distributed through registries.

**Interview line:** "OCI standards help images and runtimes work across different compatible container tools."

## 16. What are common Dockerfile best practices and how do you enforce them?

Good practices include:

1. Use a trusted, maintained base image and pin versions or digests where reproducibility matters.
2. Use multi-stage builds so compilers and build tools do not remain in the final image.
3. Keep the build context small with `.dockerignore`.
4. Combine related package operations and clean package caches in the same layer.
5. Run as a non-root user where possible.
6. Use exec form for the application command.
7. Do not put passwords, tokens, or private keys in the image.
8. Add a suitable health check when the image owner can define one reliably.
9. Scan images and dependencies for known vulnerabilities.
10. Rebuild regularly to pick up security fixes.

**Enforcement:** Use Dockerfile linters (for example, Hadolint), image scanners, policy checks in CI, trusted base-image policies, and code review. A tool can detect many issues, but teams still need to decide which rules are appropriate.

## 17. How do you analyze an image to find what is making it large?

Start with:
```bash
docker image ls
docker history --no-trunc my-image:tag
docker image inspect my-image:tag
```

Then inspect layer contents with an image-analysis tool such as `dive`. Look for:
- Large package installations or build dependencies.
- Files copied accidentally (for example, `.git`, test data, or local caches).
- Duplicate files across layers.
- Large logs, binaries, or package caches.
- A large base image.

**Important:** Deleting a file in a later Dockerfile layer does not remove the bytes from an earlier layer. Install and clean up in the same build step, or use multi-stage builds.

---

# 3. Running containers and managing resources

## 18. How do memory limits and OOM kills work for containers?

Docker uses cgroups to account for and limit a container's memory. If a container reaches its hard memory limit and the kernel cannot reclaim enough memory, a cgroup OOM event can occur and the kernel may kill one or more processes in that cgroup.

Check:
```bash
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' CONTAINER
docker stats
```

On a Linux host, cgroup v2 files such as `memory.current`, `memory.max`, and `memory.events` can provide deeper evidence. The `oom_kill` counter is especially useful.

**Important distinction:** A container-level OOM is constrained to the relevant cgroup. A host-level OOM occurs when the host itself runs out of memory and can affect processes outside one container too.

## 19. What is the difference between --cpus, --cpu-shares, and --cpuset-cpus?

| Option | Meaning |
|---|---|
| `--cpus` | Sets a CPU quota, such as 1.5 CPUs |
| `--cpu-shares` | Sets relative CPU weight when CPU time is contested; it is not a hard CPU limit |
| `--cpuset-cpus` | Restricts the container to selected logical CPUs |

Examples:
```bash
docker run --cpus=1.5 nginx
docker run --cpu-shares=512 nginx
docker run --cpuset-cpus="0,2" nginx
```

**Easy memory trick:** cpus = how much CPU time; shares = relative priority under contention; cpuset = which CPUs it may use.

## 20. How do you monitor containers in production?

Monitor the application, the container, and the host.

- **Application:** request rate, latency, error rate, queue depth, and business-level metrics.
- **Container:** CPU, memory, restarts, exit codes, throttling, network, and filesystem usage.
- **Host:** CPU, memory pressure, disk space, disk I/O, network errors, and kernel events.
- **Logs and traces:** centralize logs and use distributed tracing to follow requests across services.

Common tools include `docker stats` for a quick view and production monitoring stacks such as Prometheus, Grafana, and an appropriate log/trace platform.

**Important:** `docker stats` is useful for troubleshooting, but it is not a complete production observability system.

## 21. How do you design a good container health check?

A good health check should:
- Test whether the service can actually do its intended work.
- Be fast, lightweight, and safe to run repeatedly.
- Use a sensible interval, timeout, start period, and retry count.
- Avoid depending on tools that are not installed in the image.
- Avoid marking a service unhealthy because of a temporary dependency issue unless that dependency is essential to serving traffic.

Example:
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD curl -fsS http://localhost:8080/health || exit 1
```

A Docker health status does not automatically restart a standalone container just because it becomes `unhealthy`. A restart policy reacts to process exit, not merely an unhealthy status. An orchestrator can use health information in its own way.

## 22. Should you run databases in Docker containers?

**Yes, it can be appropriate**, especially for development, testing, CI, and well-managed production platforms.

For production, consider:
- Persistent storage with tested backups and restore procedures.
- Storage performance and durability.
- Replication, failover, and recovery.
- Monitoring, upgrades, security, and operational expertise.
- Whether a managed database service reduces operational risk.

**Interview answer:** "Running a database in a container is not automatically wrong. The important parts are persistent storage, reliable backups, recovery, performance, and operational ownership."

## 23. What is live-restore?

Docker's `live-restore` feature allows eligible standalone containers to keep running when the Docker daemon is stopped or restarted.

Example daemon configuration:
```json
{
  "live-restore": true
}
```

It can reduce downtime during daemon maintenance, but it does not make the daemon highly available and does not protect against host failure. Some daemon configuration changes can prevent containers from being restored correctly.

---

# 4. Storage and networking

## 24. What are Docker volume drivers and how can you use NFS?

A volume driver controls how and where a Docker volume is stored. The default `local` driver stores data on the Docker host. Other drivers or plugins can integrate with external storage systems.

For an NFS-backed volume, one common Linux example is:
```bash
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=10.0.0.20,rw,nfsvers=4 \
  --opt device=:/exports/appdata \
  appdata
```

Mount it:
```bash
docker run -d --name app -v appdata:/data my-image
```

The NFS server must be reachable and correctly configured. Check permissions, network reliability, mount options, and backup strategy. NFS behaviour and options vary by environment.

## 25. How do you back up and restore a volume?

A simple approach is to mount the volume into a temporary container and create an archive.

**Backup:**
```bash
docker run --rm \
  -v appdata:/data:ro \
  -v "$PWD":/backup \
  alpine \
  tar czf /backup/appdata-backup.tgz -C /data .
```

**Restore into an existing empty volume:**
```bash
docker run --rm \
  -v appdata:/data \
  -v "$PWD":/backup \
  alpine \
  sh -c 'tar xzf /backup/appdata-backup.tgz -C /data'
```

For databases, a filesystem archive alone may not be application-consistent if writes are happening. Prefer database-native backups or quiesce the database, and test restores regularly.

## 26. How does the default bridge network work under the hood?

On a typical Linux Docker Engine host, the default `bridge` network uses a Linux bridge (commonly `docker0`), virtual Ethernet pairs, IP addresses, and firewall/NAT rules.

A simplified flow:
1. Docker creates a Linux bridge on the host.
2. Each container gets a network namespace and a virtual Ethernet interface.
3. One end of the virtual pair is inside the container; the other connects to the bridge.
4. Containers on the same bridge can communicate using their IP addresses, subject to firewall rules.
5. Published ports use host networking and NAT/firewall rules to forward traffic to the container.

**Important:** The default bridge network does not provide the same automatic container-name DNS experience as a user-defined bridge. For normal application stacks, a user-defined bridge is usually preferred.

## 27. How does DNS work inside containers?

On user-defined Docker networks, Docker provides embedded DNS (commonly reachable at `127.0.0.11` inside the container). It can resolve container and service names on that network and forward external DNS queries to configured upstream resolvers.

On the default bridge, name-based discovery is more limited; use a user-defined network for automatic container-name resolution.

Useful checks:
```bash
docker exec CONTAINER cat /etc/resolv.conf
docker exec CONTAINER getent hosts another-container
```

At scale, DNS problems can be caused by slow upstream resolvers, packet loss, conntrack pressure, too many lookups, short timeouts, or application-side DNS caching behaviour.

## 28. How do you enable and troubleshoot IPv6 for Docker networks?

IPv6 support depends on the Docker Engine version, host kernel, daemon configuration, and network setup. A typical daemon configuration may enable IPv6 and define a non-conflicting IPv6 address pool.

Example concept:
```json
{
  "ipv6": true,
  "fixed-cidr-v6": "fd00:1234:5678:1::/64"
}
```

For user-defined networks, configure IPv6 explicitly where supported:
```bash
docker network create --ipv6 my-ipv6-net
```

Troubleshoot by checking:
```bash
docker info
docker network inspect my-ipv6-net
ip -6 addr
ip -6 route
```

Also verify host routing, firewall rules, router advertisements or static routes, DNS AAAA records, and whether the upstream network actually routes the chosen prefix. Do not copy the example prefix into production without planning an address range.

## 29. How do you avoid Docker address-pool conflicts with corporate networks and VPNs?

Choose Docker subnets that do not overlap with:
- Corporate LAN ranges.
- VPN client and remote-site ranges.
- Cloud VPC/VNet ranges.
- Kubernetes pod and service CIDRs.
- Other Docker networks.

Inspect current routes and networks:
```bash
ip route
docker network ls
docker network inspect bridge
```

Configure Docker's default address pools in the daemon configuration using ranges approved by the network team. Then recreate networks as required.

**Why it matters:** Overlapping routes can send traffic to the wrong interface, causing confusing connectivity failures—especially when a VPN is connected.

## 30. What storage I/O performance considerations apply to containers?

Important factors include:
- The host filesystem and storage device (SSD, NVMe, network storage).
- The container writable layer and copy-on-write overhead.
- Volume type: named volume, bind mount, or network volume.
- Filesystem mount options, caching, and sync behaviour.
- IOPS, throughput, latency, queue depth, and inode usage.
- Whether multiple containers compete for the same disk.

For write-heavy workloads such as databases, use properly provisioned volumes rather than relying on the container writable layer. Benchmark with realistic workloads and monitor host-level disk latency and queueing.

---

# 5. Security, operations, and troubleshooting

## 31. How should you handle secrets with Docker?

Do not put secrets in a Dockerfile, image layer, source repository, or ordinary build argument. Those values can leak through image history, build metadata, logs, or source control.

Better options:
- Use a dedicated secret manager or platform secret store.
- Use BuildKit secret mounts for secrets needed only during image builds.
- At runtime, inject secrets through a controlled mechanism and restrict file permissions.
- Rotate credentials and audit access.
- Avoid printing secrets in logs or environment dumps.

Docker Swarm secrets are encrypted in transit and at rest in the Swarm manager's Raft log and are mounted into authorized service containers as files. Docker Compose secrets provide a convenient file-based mechanism, but their security depends on the Compose implementation and how the secret is sourced and stored. Do not assume local Compose secrets have the same protection as Swarm or a dedicated secret manager.

## 32. How can you monitor Docker events?

Use:
```bash
docker events
```

Filter examples:
```bash
docker events --filter type=container
docker events --filter event=die
docker events --since 10m
```

Docker events provide a real-time stream of lifecycle and daemon events, such as container creation, start, stop, destroy, network changes, and image operations.

For production, send events to a monitoring or alerting system if you need durable history. The event stream alone is not a replacement for application logs or metrics.

## 33. What is the risk of mounting /var/run/docker.sock into a container?

The Docker socket gives access to the Docker daemon API. A process that can control the daemon can often create privileged containers, mount host paths, or otherwise gain control of the host.

**Simple answer:** Mounting the Docker socket into a container can effectively give that container root-equivalent control over the Docker host.

Avoid it unless absolutely necessary. If required, use a narrowly scoped alternative such as a controlled API proxy, strict access controls, and a clear threat model. Read-only mounting of the socket does not make API access safe.

## 34. Why do containers survive a Docker daemon restart, and what is the shim's role?

On Linux, Docker commonly uses containerd and a per-container runtime shim (often `containerd-shim`). The shim stays between the container process and the higher-level runtime/daemon.

It helps keep the container process running and preserves its lifecycle/stdio handling even if the Docker daemon or containerd management connection is restarted, depending on the failure and configuration.

**Simple answer:** The daemon manages containers, but it is not necessarily the process directly keeping every container application alive. The shim helps decouple the running container from the daemon's lifetime.

## 35. The Docker daemon is unresponsive. How do you troubleshoot?

Use a safe, step-by-step approach:

1. Check host health first: CPU, memory, disk space, disk I/O, and kernel messages.
2. Check service status and logs:
   ```bash
   systemctl status docker
   journalctl -u docker --since "30 minutes ago"
   ```
3. Check containerd:
   ```bash
   systemctl status containerd
   journalctl -u containerd --since "30 minutes ago"
   ```
4. Check for a full filesystem, inode exhaustion, corrupted storage, or stuck mounts.
5. Check whether a specific API request, plugin, network operation, or storage operation is blocking.
6. Preserve logs and evidence before restarting services.
7. Restart the daemon only after assessing the impact and live-restore configuration.

**Interview point:** Do not immediately delete `/var/lib/docker`. It contains important Docker state and may contain persistent data.

## 36. How do you monitor containers in production?

A practical monitoring setup combines:
- Metrics: CPU, memory, throttling, restarts, network, disk, and application metrics.
- Logs: centralized, searchable, structured logs.
- Traces: end-to-end request tracing across services.
- Alerts: actionable alerts tied to service-level objectives.
- Host monitoring: kernel, disk, network, and daemon health.

Use dashboards to connect symptoms. For example, high latency plus CPU throttling and an increased request queue suggests a different issue from high latency plus database connection errors.

## 37. How do you diagnose CPU throttling in a container?

First check live usage:
```bash
docker stats
```

Then inspect the container's cgroup CPU statistics. With cgroup v2, `cpu.stat` includes values such as `nr_periods`, `nr_throttled`, and `throttled_usec`. Increasing throttling counters indicate the workload is being limited by its CPU quota.

Also check:
- Configured `--cpus` / quota.
- Host CPU saturation and noisy neighbours.
- Application thread count and CPU profile.
- Whether the workload needs a higher quota, better code, or horizontal scaling.

Do not confuse high CPU usage with throttling: a container can use its full allowed CPU without being throttled for long periods.

## 38. How do you diagnose and distinguish container-level OOM from host-level OOM?

**Container-level investigation:**
```bash
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' CONTAINER
docker stats
```
On cgroup v2, inspect the container's cgroup `memory.events` and `memory.max`. An increasing `oom_kill` count is useful evidence.

**Host-level investigation:**
```bash
free -h
dmesg -T | grep -i -E 'out of memory|killed process'
journalctl -k
```

A container-level OOM is associated with a memory cgroup limit. A host-level OOM occurs when the host is under global memory pressure and the kernel chooses a process to kill.

Check timestamps and correlate kernel logs, container exit status, cgroup counters, and host memory metrics. Exit code 137 alone does not prove an OOM; it can also mean the process received SIGKILL for another reason.

## 39. A high-traffic service behind published ports drops connections intermittently. What do you investigate?

Work from the outside in:

1. **Application:** connection limits, worker/thread pools, file descriptors, accept queue, keep-alive, and application errors.
2. **Container:** CPU throttling, memory pressure, restarts, and process limits.
3. **Host:** CPU, NIC drops/errors, conntrack table, ephemeral ports, file descriptors, and kernel logs.
4. **Docker networking:** published-port NAT/firewall rules, bridge configuration, MTU, and packet drops.
5. **Load balancer/client:** health checks, idle timeouts, retry behaviour, TLS settings, and connection draining.
6. **Evidence:** compare packet captures and metrics on the client, host, and container sides.

Useful commands:
```bash
docker stats
ss -s
ss -lnt
ip -s link
nstat
journalctl -k
```

Avoid changing multiple network settings at once. Measure where the connection is lost, then test one change at a time.

## 40. Intermittent DNS timeouts occur in containers at scale. What are possible causes?

Possible causes include:
- Upstream DNS resolver overload or network latency.
- Packet loss or firewall/conntrack exhaustion.
- Too many DNS queries due to missing application caching.
- Short resolver timeouts or retry storms.
- Large DNS responses, truncation, or TCP fallback problems.
- Search-domain expansion causing extra queries.
- Resolver limits or local DNS proxy overload.
- Application runtimes caching DNS results for too long—or not at all.

Check `/etc/resolv.conf`, query latency, resolver logs, packet captures, UDP/TCP 53 reachability, and DNS query volume. Compare failures across hosts and networks to identify whether the issue is local or upstream.

## 41. How do you tune a containerized service to handle around 10,000 concurrent connections?

Do not start by blindly increasing limits. First determine the protocol, traffic pattern, request rate, average connection lifetime, and memory used per connection.

Then review:
- Application architecture: asynchronous/non-blocking I/O where appropriate.
- File descriptor limits (`ulimit -n`) and process limits.
- Application worker, thread, and connection-pool settings.
- Host kernel networking limits, listen backlog, and ephemeral port availability.
- Load balancer idle timeouts, keep-alive, and connection draining.
- CPU and memory limits, including memory per connection.
- Network bandwidth, packet rate, conntrack capacity, and NIC queues.
- Horizontal scaling and load distribution.

Run load tests that resemble real traffic and watch latency percentiles, errors, CPU throttling, memory, open file descriptors, and connection states.

**Interview line:** "I would measure the bottleneck first, then tune the application, OS, container limits, and load balancer together."

## 42. How do you speed up image pulls when scaling to hundreds of nodes?

Options include:
- Use smaller images and remove unnecessary layers/files.
- Use a registry close to the compute nodes or a regional mirror/cache.
- Reuse common base layers across services.
- Pre-pull frequently used images before a rollout.
- Limit simultaneous pulls to avoid overwhelming the registry or network.
- Use immutable tags/digests and avoid repeatedly pulling needlessly changing tags.
- Consider peer-to-peer distribution or supported lazy-pulling snapshotters for suitable workloads.

Measure whether the bottleneck is registry throughput, network bandwidth, decompression CPU, disk I/O, or image size. Lazy pulling can reduce startup delay, but it may shift image-data retrieval to runtime and needs compatible snapshotter and registry support.

## 43. How do you run GPU workloads in containers?

You need compatible host GPU drivers, a supported container runtime/toolkit, and an image containing the required user-space libraries.

For NVIDIA GPUs, install and configure the NVIDIA Container Toolkit on the host, then run a container with GPU access, for example:
```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

The exact image tag and toolkit version must match the supported driver/runtime combination. Validate GPU visibility inside the container and monitor utilization, memory, and errors.

---

# 6. Internals and advanced topics

## 44. Walk through everything that happens when you run `docker run nginx`.

A simplified sequence is:

1. The Docker CLI sends a request to the Docker daemon through its API.
2. Docker checks whether the `nginx` image exists locally.
3. If it is missing, Docker contacts the registry, authenticates if required, and downloads the image manifest and missing layers.
4. Docker prepares the container's writable layer or snapshot.
5. Docker sets up namespaces, cgroups, mounts, environment variables, and other container settings.
6. Docker/containerd asks the OCI runtime (commonly `runc`) to create and start the container process.
7. Networking is configured. For a default `docker run nginx` without `-p`, the container is normally reachable through its Docker network, but its port is not automatically published to the host.
8. Nginx starts as the container's main process.
9. Docker reports the container status and manages its lifecycle.

**Important:** The exact internal sequence and components vary with Docker Engine version, platform, runtime, and network configuration.

## 45. What does runc actually do to create a container?

`runc` is a low-level OCI runtime. It reads an OCI runtime configuration (the bundle's `config.json`) and asks the Linux kernel to create the isolated process environment.

In simple terms, it sets up namespaces, cgroups, mounts, capabilities, security settings, and the process, then starts the configured application.

**Remember the layers:**
- Docker CLI: user command.
- Docker daemon: high-level management API.
- containerd: container lifecycle and image management.
- containerd-shim: manages the container process connection/lifecycle.
- runc: creates and starts the OCI container process.

The precise architecture can differ by installation and runtime configuration.

## 46. How does an image pull work at the registry protocol level?

At a high level, a registry pull follows the OCI/Docker Registry HTTP API flow:

1. The client requests the image manifest or manifest list for a repository and tag/digest.
2. If authentication is needed, the registry may return an authentication challenge; the client obtains a token and retries.
3. The manifest identifies the image configuration and layer blobs.
4. For a multi-platform image, the client selects the manifest matching the target OS and CPU architecture.
5. The client downloads the required blobs by digest.
6. The client verifies content using the digests, stores the content, and unpacks layers for use by the image store/snapshotter.

**Key point:** Images are content-addressed. Digests help verify that downloaded content matches what the manifest describes. A tag is a human-friendly reference and can be moved; a digest identifies specific content.

## 47. What are snapshotters and the containerd image store, and why does lazy pulling matter?

A **snapshotter** is a containerd component that manages the filesystem snapshots used for image layers and container writable filesystems. It performs a role similar to classic Docker storage drivers, but through containerd's snapshotter interface.

The **containerd image store** stores image content and metadata and works with snapshotters. Docker Engine 29.0 and later uses it by default on fresh installations; upgraded installations may continue using the legacy image store until configured otherwise.

**Lazy pulling** allows a container to start before every image byte has been downloaded. A remote snapshotter fetches file data when it is needed. This can reduce startup time and network bursts for large images, but requires compatible image formats, snapshotters, and registry behaviour.

## 48. What is checkpoint/restore (CRIU) for containers and where is it useful?

CRIU (Checkpoint/Restore In Userspace) is a Linux tool that can save the state of a running process and later restore it.

For containers, checkpoint/restore can be useful for:
- Moving certain workloads between compatible hosts.
- Suspending and resuming long-running jobs.
- Reducing restart time for suitable workloads.
- Debugging or testing process-state recovery.

It has important limitations: kernel, CPU, filesystem, networking, runtime, and application compatibility matter. Not every application or workload can be checkpointed and restored reliably. It is not a general replacement for high availability or application-level recovery.

## 49. Why can PID 1 in a container ignore SIGTERM?

In Linux, PID 1 has special signal-handling behaviour. If the process running as PID 1 does not install handlers for signals such as SIGTERM, those signals may not behave as developers expect.

This can make `docker stop` wait for its timeout and then send SIGKILL.

**Solutions:**
- Make the application handle SIGTERM and shut down gracefully.
- Use exec form in the Dockerfile so the application becomes PID 1.
- Use a small init process such as `--init` when the application needs signal forwarding and child-process reaping.

Example:
```bash
docker run --init my-image
```

## 50. How do you move Docker's storage to another disk, and what filesystems are supported?

First identify which storage backend is in use and which directories contain the data. On a traditional Docker storage-driver setup, Docker's `data-root` can be changed in `/etc/docker/daemon.json`.

Example:
```json
{
  "data-root": "/mnt/docker-data"
}
```

A safe high-level migration is:
1. Stop workloads and plan downtime.
2. Stop Docker and the relevant containerd service as required by the installed setup.
3. Copy the data while preserving ownership, permissions, hard links, and extended attributes.
4. Update the configuration and mount the new disk reliably at boot.
5. Start services and verify images, containers, and volumes.
6. Keep the old data until validation and backups are complete.

**Filesystem support:** It depends on the selected storage driver/snapshotter and kernel. For classic `overlay2`, use a supported Linux filesystem and kernel combination; XFS must have `ftype=1` (d_type support) enabled. Do not assume every filesystem or network filesystem is suitable.

**Version note:** With Docker Engine 29.0+ fresh installations using the containerd image store, image contents and snapshots are stored under containerd's data directory (commonly `/var/lib/containerd`), while other Docker data remains under `/var/lib/docker`. Changing Docker's `data-root` alone does not move containerd's image/snapshot data; configure containerd's root separately. Always follow the documentation for the exact Engine version and back up before migration.

## 51. How do Compose secrets and configs work?

**Configs** are for non-sensitive configuration files. **Secrets** are for sensitive values such as passwords and tokens.

A Compose file can declare them and grant access to selected services:
```yaml
services:
  app:
    image: my-app:1.0
    secrets:
      - db_password
    configs:
      - source: app_config
        target: /etc/myapp/config.yaml

secrets:
  db_password:
    file: ./secrets/db_password.txt

configs:
  app_config:
    file: ./config/app.yaml
```

The application reads the mounted files, commonly under `/run/secrets/` for secrets. Exact support and security behaviour depend on the Compose implementation and deployment mode. Local file-backed Compose secrets do not automatically provide encrypted secret storage; protect the source files and use a dedicated secret manager for stronger production requirements.

---

# 7. Scenario-based interview questions

## 52. What are the limits of Docker-based deployments, and when do you move to Kubernetes?

Docker Engine is excellent for building and running containers, but managing a large fleet manually becomes difficult.

You may need an orchestrator when you require:
- Scheduling across many machines.
- Automatic rescheduling after node failure.
- Service discovery and load balancing.
- Rolling updates and rollbacks.
- Desired-state management and autoscaling.
- Standardized secrets, configuration, and policy controls.

Kubernetes is one option when the operational complexity and scale justify it. It also adds complexity: cluster upgrades, networking, storage, security, and observability need skilled ownership.

**Interview answer:** "I would move when we need reliable multi-node orchestration and self-healing beyond what a small Docker or Compose setup can manage—not just because Kubernetes is popular."

## 53. How would you migrate a fleet of Compose-based services to Kubernetes with minimal risk?

Use a gradual migration rather than moving everything at once.

1. Inventory services, dependencies, ports, volumes, secrets, resource needs, and startup order.
2. Identify stateful services and decide whether they should move to managed services or Kubernetes storage.
3. Containerize and standardize health checks, logs, metrics, and configuration.
4. Translate Compose services into Kubernetes Deployments, Services, ConfigMaps, Secrets, and persistent storage where appropriate.
5. Build CI/CD, image scanning, policy checks, and deployment automation.
6. Test in a non-production cluster, including failure, load, backup, and restore tests.
7. Migrate one low-risk service first.
8. Use canary or blue/green traffic shifting and monitor service-level indicators.
9. Keep a rollback path and avoid changing application architecture and platform at the same time.
10. Migrate in waves and retire the old setup only after validation.

**Key point:** The safest migration is incremental, measurable, and reversible.

## 54. After a deployment, containers restart in a loop and the service is down. Walk through your response.

I would first stabilize the service, then find the cause.

**Step 1 — Confirm the impact**
```bash
docker ps -a
docker compose ps
```
Check which containers are restarting, when it began, and which users or services are affected.

**Step 2 — Read logs and exit details**
```bash
docker logs --tail=200 CONTAINER
docker inspect CONTAINER
docker inspect -f '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' CONTAINER
```

**Step 3 — Check recent changes**
Compare the deployed image digest, environment variables, configuration, secrets, mounted files, and dependency versions with the last known-good deployment.

**Step 4 — Check common causes**
- Application startup exception or incorrect command.
- Missing or invalid environment variable/secret/config file.
- Database or downstream dependency unavailable.
- Wrong port, permissions, or mount path.
- Failed health check or incorrect startup timing.
- Memory limit causing OOM kill.
- CPU/resource pressure or host disk full.
- Image built for the wrong architecture.

**Step 5 — Restore service**
If the new release is clearly responsible, roll back to the last known-good image/configuration using the deployment process. Do not repeatedly restart without understanding the failure.

**Step 6 — Verify**
Check container stability, health endpoint, logs, request success rate, latency, and dependent services.

**Step 7 — Prevent recurrence**
Add deployment validation, startup/readiness checks, resource alerts, rollback automation, and a post-deployment smoke test.

**Interview line:** "I check status, logs, exit code and OOM state first; compare the release changes; roll back if needed; then verify service health before doing a deeper root-cause analysis."

## 55. How would you design a secure, observable, cost-efficient container platform for about 100 microservices?

I would design it around standard patterns rather than treating every service differently.

### Platform and deployment
- Use a managed Kubernetes platform if the team needs multi-node scheduling, self-healing, service discovery, and controlled rollouts.
- Separate environments and use namespaces, quotas, and clear ownership.
- Use reusable Helm charts or Kustomize bases, but allow controlled service-specific settings.
- Use Git-based CI/CD with progressive delivery, rollback, and environment promotion.

### Security
- Use trusted, minimal, regularly rebuilt base images.
- Scan images and dependencies; generate SBOMs and provenance where possible.
- Run as non-root, drop unnecessary Linux capabilities, and use read-only root filesystems where practical.
- Apply network policies and least-privilege RBAC.
- Store secrets in a dedicated secret manager and rotate them.
- Sign images and enforce admission policies for approved images and settings.

### Reliability and scaling
- Define resource requests and limits based on measured usage.
- Use startup, readiness, and liveness probes correctly.
- Set disruption budgets and multiple replicas for critical stateless services.
- Use autoscaling based on meaningful metrics.
- Design graceful shutdown, retries, timeouts, and circuit breakers.
- Keep stateful workloads on suitable managed or persistent storage with tested recovery.

### Observability
- Standardize structured logs, metrics, and distributed tracing.
- Track service-level indicators such as availability, latency, and error rate.
- Create actionable alerts and dashboards by service and platform layer.
- Monitor cluster nodes, network, storage, image pulls, and control-plane health.

### Cost management
- Right-size CPU and memory from real usage.
- Scale workloads down when demand falls where safe.
- Use autoscaling and efficient node pools.
- Reduce image size and unnecessary log retention.
- Track cost by team, namespace, and service.

### Operations
- Define platform ownership, on-call procedures, upgrade windows, backup/restore tests, and disaster-recovery objectives.
- Test failure scenarios and capacity before production changes.
- Start with a small pilot, then onboard services in waves.

**Interview summary:** "For 100 microservices, I would provide a secure Kubernetes platform with standard deployment templates, least-privilege security, resource governance, centralized observability, progressive delivery, autoscaling, and clear operational ownership."

---

# 8. Useful Docker commands for revision

| Purpose | Command |
|---|---|
| Show running containers | `docker ps` |
| Show all containers | `docker ps -a` |
| Show images | `docker images` |
| Download an image | `docker pull nginx` |
| Build an image | `docker build -t myapp:1.0 .` |
| Run a container | `docker run -d --name web -p 8080:80 nginx` |
| Stop a container | `docker stop web` |
| Start a container | `docker start web` |
| Restart a container | `docker restart web` |
| Remove a container | `docker rm web` |
| Remove an image | `docker rmi nginx` |
| View container logs | `docker logs web` |
| Follow logs | `docker logs -f web` |
| Open a shell | `docker exec -it web sh` |
| View resource usage | `docker stats` |
| Inspect a container | `docker inspect web` |
| View networks | `docker network ls` |
| View volumes | `docker volume ls` |
| View Docker disk usage | `docker system df` |
| View Docker events | `docker events` |
| Clean unused objects | `docker system prune` |

**Caution:** `docker system prune` removes unused Docker objects. Review what it will remove before using it on a production host. Add `--volumes` only when you deliberately intend to remove unused volumes.

---

# 9. Quick interview revision tips

1. Start with a one-sentence definition.
2. Explain the difference using a small example.
3. Mention one practical use case.
4. For troubleshooting questions, explain the order in which you investigate.
5. Do not claim that a single command proves the root cause. Correlate logs, metrics, configuration, and host evidence.
6. Be clear about the difference between Docker Engine, containerd, runc, and Kubernetes.
7. If you do not know a detail, explain how you would verify it safely.

## Official documentation for further reading

- [Docker documentation](https://docs.docker.com/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Engine resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker storage](https://docs.docker.com/engine/storage/)
- [Docker networking](https://docs.docker.com/engine/network/)
- [Docker security](https://docs.docker.com/engine/security/)
- [Docker containerd image store and snapshotters](https://docs.docker.com/engine/storage/containerd/)
- [OCI specifications](https://opencontainers.org/)
- [Linux cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)

---

*Note: Docker behaviour and feature availability can differ by Docker Engine version, operating system, kernel, and deployment mode. Verify version-specific commands and production settings against the official documentation for your environment.*
