---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Kubernetes Pod Resource Management and Allocation Mechanics]]"
sub_type: core-concept
source_type: documentation
source_url: "https://kubernetes.io/docs/concepts/workloads/pods/init-containers/#resource-sharing"
author: "Kubernetes SIG Node / Inflow Notes"
course_title: "Kubernetes Deep Intuition Series"
tags:
  - kubernetes/init-containers
  - kubernetes/sidecars
  - kubernetes/resource-management
---

# Kubernetes Pod Resource Management - Effective Resource Calculation, Native Sidecars, and Init Peak Math

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Kubernetes Pod Resource Management and Allocation Mechanics]] > **Effective Resource Calculation, Native Sidecars, and Init Peak Math**

---

## 📑 Pod Resource Scheduling Math Across Multi-Phase Lifecycles

Kubernetes does not simply sum the compute resources declared in a Pod specification. Instead, `kube-scheduler` models the workload across two distinct lifecycle phases—the **Initialization Phase** and the **Running Phase**—and allocates node capacity based on whichever requirement is higher:

$$\text{Effective Pod Resource} = \max(\text{Effective Init Phase},\ \text{Running Phase})$$

```mermaid
flowchart TD
    InitPhase["Initialization Phase (Startup)"]
    RunPhase["Running Phase (Steady State)"]
    
    InitCalc["Peak Demand: Init_k + Native Sidecars declared before k"]
    RunCalc["Concurrent Sum: All Apps + All Native Sidecars"]
    
    InitPhase --> InitCalc
    RunPhase --> RunCalc
    
    InitCalc --> Max{"Max(Init, Running)"}
    RunCalc --> Max
    
    Max --> EffectiveReq["Effective Pod Request / Limit\n(Reserved on Node for Pod Lifetime)"]
```

---

### 1. The Running Phase Equation
In the steady-state running phase, all main application containers declared under `spec.containers` execute concurrently with all active **native sidecars** (containers in `spec.initContainers` configured with `restartPolicy: Always`). Their resources are additive:

$$\text{Running Phase Demand} = \sum_{\text{app} \in \text{containers}} \text{Resource}_{\text{app}} + \sum_{\text{sidecar} \in \text{NativeSidecars}} \text{Resource}_{\text{sidecar}}$$

---

### 2. The Initialization Phase Equation (Declaration Order Sensitivity)
Standard init containers execute sequentially and terminate before application containers begin. However, native sidecars start in order and **remain online throughout the initialization phase**.

For each regular init container $k$ declared in `spec.initContainers`:
$$\text{Instantaneous Demand}_k = \text{Resource}_{\text{Init}_k} + \sum_{s < k,\ s \in \text{NativeSidecars}} \text{Resource}_s$$

The overall peak requirement across initialization is the maximum instantaneous demand observed across all steps:
$$\text{Effective Init Phase} = \max\left(\max_{k \in \text{RegularInits}} (\text{Instantaneous Demand}_k),\ \sum_{s \in \text{NativeSidecars}} \text{Resource}_s \right)$$

---

### 3. Worked Walkthrough: Why Order Matters
Suppose a Pod defines:
- `sidecar-proxy` (native sidecar: `restartPolicy: Always`): `100m` CPU
- `db-migrate` (regular init container): `500m` CPU
- `main-app` (main container): `300m` CPU

#### Case A: Native Sidecar Declared FIRST
1. `sidecar-proxy` starts: `100m` CPU.
2. `db-migrate` starts alongside the running sidecar: $100\text{m} + 500\text{m} = \mathbf{600\text{m CPU}}$ (Init Peak).
3. `db-migrate` completes. `main-app` starts alongside sidecar: $100\text{m} + 300\text{m} = \mathbf{400\text{m CPU}}$ (Running Phase).
4. **Effective Pod Request:** $\max(600\text{m}, 400\text{m}) = \mathbf{600\text{m CPU}}$.

#### Case B: Regular Init Declared FIRST
1. `db-migrate` runs alone: $\mathbf{500\text{m CPU}}$ (Init Peak). It terminates (exit code 0).
2. `sidecar-proxy` starts: `100m` CPU.
3. `main-app` starts alongside sidecar: $100\text{m} + 300\text{m} = \mathbf{400\text{m CPU}}$ (Running Phase).
4. **Effective Pod Request:** $\max(500\text{m}, 400\text{m}) = \mathbf{500\text{m CPU}}$.

> [!TIP]
> **Capacity Optimization Rule:** Simply placing non-networked initialization tasks (database migrations, disk volume chown, config downloading) *before* native sidecars drops the Pod's permanent node reservation by **100m CPU**!

---

### 4. Lifetime Reservation Invariant
Even after `db-migrate` finishes and exits with code 0:
* The node **continues to hold the 600m reservation** for the entire lifetime of the Pod.
* `kubectl describe node` will display the 600m under `Allocated resources`.
* This prevents scheduler deadlocks if the Pod ever restarts and init containers must re-execute.

*Read more in [[Reference Notes/0-6-1_pod_lifecycle_probes_and_containers.md#4-initialization-and-multi-container-patterns-init--sidecar-containers]]*
