---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Kubernetes Pod Resource Management and Allocation Mechanics]]"
sub_type: pitfall
source_type: documentation
source_url: "https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"
author: "Kubernetes SIG Scheduling / Inflow Notes"
course_title: "Kubernetes Deep Intuition Series"
tags:
  - kubernetes/scheduling
  - kubernetes/cgroups
  - kubernetes/pitfall
  - kubernetes/resource-management
---

# Kubernetes Pod Resource Management - Requests vs Limits, Node Bin-Packing, and Kernel Cgroups Traps

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Kubernetes Pod Resource Management and Allocation Mechanics]] > **Requests vs Limits, Node Bin-Packing, and Kernel Cgroups Traps**

---

## 📑 The Architecture Boundary: Requests vs Limits

In Kubernetes compute architecture, **Requests** and **Limits** serve two fundamentally different systems:

| Dimension | Requests | Limits |
| :--- | :--- | :--- |
| **Evaluating System** | `kube-scheduler` (Control Plane) | Linux Kernel `cgroups` (Worker Node) |
| **Primary Purpose** | Node placement, capacity reservation, bin-packing | Runtime ceiling, noisy-neighbor containment |
| **Enforcement Action** | Pod rejected into `Pending` if unschedulable | CPU: CFS throttling; Memory: OOMKill (Exit 137) |
| **Overcommitment** | Hard constraint ($\le 100\%$ Node Allocatable) | Can safely exceed physical host capacity ($>100\%$) |

---

### 1. Node Bin-Packing Uses Requests, NOT Limits
When placing a Pod, the scheduler checks whether:
$$\sum_{\text{assigned pods}} \text{Requests} + \text{New Pod Request} \le \text{Node Allocatable}$$

Limits are **completely invisible** to the scheduler during filtering and ranking. A node with 4 CPU cores can host 10 Pods each with a limit of 4 CPUs, provided their combined *requests* fit within the node's allocatable capacity.

---

### 2. Gotcha 1: The "Limit Without Request" Mutation Trap
When an engineer writes a manifest specifying `limits` but omitting `requests`:
```yaml
containers:
- name: worker
  image: busybox
  resources:
    limits:
      cpu: "2"
      memory: "4Gi"
    # requests omitted!
```
* **The Hidden Mutation:** The Kubernetes API server automatically copies the limits into requests:
  $$\text{requests.cpu} = \text{limits.cpu} = \text{"2"}$$
  $$\text{requests.memory} = \text{limits.memory} = \text{"4Gi"}$$
* **The Failure Loop:** Because the Pod now requests 2 CPUs and 4Gi RAM, it fails to schedule on smaller nodes, generating `0/N nodes are available: Insufficient cpu`. The engineer falsely believes limits are controlling scheduling, unaware of the automated mutation.

---

### 3. Gotcha 2: The "Unbounded" Limit & ResourceQuota Trap
The two-phase $\max(\text{Init}, \text{Running})$ calculation applies equally to Limits:
$$\text{Effective Pod Limit} = \max(\text{Effective Init Limits},\ \text{Running Limits})$$

* **The Unbounded Rule:** If **any container** (including regular init containers or native sidecars) omits a limit for a resource, the Pod's effective limit for that resource is treated as **unbounded ($\infty$)**.
* **Admission Controller Rejection:** If a namespace enforces a `ResourceQuota` requiring CPU or Memory limits, submitting a Pod where an init container or sidecar omits limits will be immediately blocked at admission time:
  ```text
  Error from server (Forbidden): pods "api-service" is forbidden: exceeded quota: compute-quota, requested: limits.cpu=unbounded...
  ```

---

### 4. Linux Cgroups Enforcement (CFS Throttling vs OOMKill)
* **CPU Limits (CFS Bandwidth Quotas):** When a container exceeds its CPU limit within a 100ms period (`cpu.cfs_period_us`), the Linux kernel pauses the process threads until the next period. The process is **never killed**, but experiences artificial latency and CPU throttling.
* **Memory Limits (Kernel OOM Killer):** When container processes attempt to allocate memory beyond `memory.max`, the Linux kernel sends `SIGKILL` (signal 9). The container terminates with **Exit Code 137**, and Kubelet registers `OOMKilled`.

*Read more in [[Reference Notes/0-3_node_mechanics_and_resource_limits.md#b-resource-requests--limits-the-fundamental-architecture-duality]]*
