You have the core intuition for **sidecars** right, while the rules for **init containers** and **requests vs. limits** have two important twists:

  

- **Sidecars accumulate (Correct):** Sidecars run concurrently alongside your main app container, so their resources **add together**.
    
- **Init containers aren't ignored (Partial twist):** Regular init containers don't sum with each other or with app containers because they run sequentially and exit, **but Kubernetes still counts them**—the Pod's effective value is whichever is **higher**: the peak initialization demand or the running app+sidecar sum.
    
- **Node scheduling uses Requests, not Limits (Flipped):** `kube-scheduler` reserves node capacity based on **requests**, not limits.
    

### 1. The Effective Pod Resource Formula

Kubernetes calculates a Pod's effective request (and effective limit) per resource (CPU, memory, etc.) by comparing two phases and taking the **maximum**:

  

$$\text{Effective Pod Resource} = \max(\text{Effective Init Phase},\ \text{Running Phase})$$

- **Running Phase (after init):** All app containers + all sidecar containers run at the same time, so Kubernetes takes their **sum**.
    
- **Init Phase (during startup):** Regular init containers run one at a time, so they do **not** sum with each other. However, **native sidecars** (defined in `initContainers` with `restartPolicy: Always`) start during init and _keep running_ through every init container listed after them.
    
    - For each regular init container, Kubernetes adds: `that init container + all native sidecars listed before it`.
        
    - The **highest** single value across that phase becomes the `Effective Init` value.
        

_(Note: If you use the older pre-native sidecar pattern—just putting a second container under `spec.containers`—it isn't active during init, so it only sums in the Running Phase.)_

  

|**Container Type**|**Runs When**|**How Resources Count**|
|---|---|---|
|**App container** (`containers`)|After init, concurrently|Summed with all other app + sidecar containers|
|**Regular init container** (`initContainers`)|Sequentially before app|Never summed with other init or app containers; compared via `max()`|
|**Native sidecar** (`initContainers` + `restartPolicy: Always`)|Starts in order during init, stays running|Summed with every subsequent init container **and** summed with all app containers|

### 2. Worked Example (Order Matters)

Suppose a Pod defines these CPU requests in order:

  

1. `initContainers[0]` — **sidecar-proxy** (`restartPolicy: Always`): `100m`
    
2. `initContainers[1]` — **db-migrate** (regular init): `500m`
    
3. `containers[0]` — **main-app**: `300m`
    

**Calculation:**

  

- **During Init:** `sidecar-proxy` starts first (`100m`) and stays alive while `db-migrate` (`500m`) runs alongside it $\rightarrow 100\text{m} + 500\text{m} = \mathbf{600\text{m}}$.
    
- **After Init (Running):** `db-migrate` exits; `sidecar-proxy` (`100m`) + `main-app` (`300m`) run together $\rightarrow \mathbf{400\text{m}}$.
    
- **Effective Pod CPU Request:** $\max(600\text{m}, 400\text{m}) = \mathbf{600\text{m}}$.
    

Even after `db-migrate` finishes and exits, the node keeps `600m` reserved for the lifetime of the Pod. Also, if you swapped `db-migrate` to run _before_ `sidecar-proxy`, the init peak would drop to `500m` instead of `600m` because the sidecar wouldn't have started yet.

### 3. Node Calculation: Requests vs. Limits

- **Requests drive scheduling and node capacity:** When placing a Pod, `kube-scheduler` sums the **effective requests** of all Pods already on a node and checks whether the remaining `Allocatable` CPU/memory can fit the new Pod's effective request. This is what you see under `Allocated resources` in `kubectl describe node`.
    
- **Limits drive runtime enforcement:** Limits are passed to the node's Linux kernel (`cgroups`) to cap actual runtime consumption—throttling CPU or OOMKilling memory if exceeded. Because limits aren't used for node bin-packing, total Pod limits on a node can safely exceed 100% of the node's physical capacity (overcommitment).
    
- **Two common gotchas:**
    
    1. **Limit without request:** If you specify a `limit` on a container and omit `request`, Kubernetes automatically copies the limit value into `request` (`request = limit`), which makes it look like limits are controlling scheduling.
        
    2. **Effective Pod limits & `ResourceQuota`:** The exact same `max(init, running)` formula applies to **effective limits**—mainly used for namespace `ResourceQuota` accounting and Pod-level cgroup ceilings—and if _any_ container omits a limit for a resource, the Pod's effective limit for that resource is treated as unbounded.