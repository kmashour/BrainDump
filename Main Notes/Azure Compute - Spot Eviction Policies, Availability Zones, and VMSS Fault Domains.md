---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Virtual Machines and Compute Infrastructure]]"
sub_type: architecture
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/compute
  - azure/vmss
  - azure/high-availability
  - azure/spot
---

# Azure Compute - Spot Eviction Policies, Availability Zones, and VMSS Fault Domains

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Virtual Machines and Compute Infrastructure]] > **Spot Eviction Policies, Availability Zones, and VMSS Fault Domains**

---

## 📑 Resiliency Topologies & Cost Optimization

Modern cloud compute design requires balancing physical high-availability SLAs against infrastructure expenditure.

---

### 1. Availability Zones vs Availability Sets
To eliminate physical single points of failure, Azure provides two clustering paradigms:

| Feature | Availability Sets (AvSets) | Availability Zones (AvZones) |
| :--- | :--- | :--- |
| **Physical Isolation** | Single datacenter; separate server racks, power supplies, and switches. | **Separate physical datacenters** with independent utility power, cooling, and networking. |
| **Fault Domains (FD)** | 2 or 3 hardware racks. | 3 distinct datacenter facilities within the regional boundary. |
| **Update Domains (UD)** | Up to 20 logical groups updated sequentially during host patching. | Automatically isolated per zone. |
| **Service Level Agreement (SLA)** | **99.95%** (for 2+ VMs across FDs) | **99.99%** (for 2+ VMs across Zones) |
| **Network Latency** | Sub-millisecond ($<0.5\text{ms}$) | Low millisecond ($<1.5\text{ms}$) round-trip. |

---

### 2. Virtual Machine Scale Sets (VMSS) Fault Domain Slicing
A Virtual Machine Scale Set (VMSS) coordinates hundreds of identical VM instances:
* **Spreading Across Zones:** When configured with `zones: ["1", "2", "3"]`, VMSS automatically balances instances symmetrically across all three physical facilities.
* **Fault Domain Spreading in Zones:** By default, VMSS distributes instances across 5 fault domains per zone, ensuring that a rack failure in Zone 1 affects only a small percentage of workloads.
* **Orchestration Modes:**
  - **Uniform Mode:** Legacy mode using identical VM definitions from a golden image.
  - **Flexible Mode (Modern Standard):** Allows mixing spot and regular VMs, heterogeneous VM sizes, and managing individual VMs inside the scale set like standalone VMs.

---

### 3. Azure Spot Virtual Machines & Eviction Mechanics
Spot VMs allow organizations to tap into unallocated Azure physical compute capacity at discounts of **up to 90%** compared to Pay-As-You-Go pricing.

```mermaid
flowchart TD
    SpotRun["Spot VM Running (Up to 90% Discount)"]
    Trigger{"Capacity Pressure OR Current Spot Price > Max Bid"}
    EvictionEvent["Azure Generates Scheduled Event (30-Second Warning)"]
    EvictAction{"Configured Eviction Policy"}
    StopDeallocate["Deallocate (Stop)\n- CPU/RAM Released\n- Disks & Static IPs Preserved & Billed\n- Auto-Restarts when capacity returns"]
    DeleteVM["Delete\n- VM & Ephemeral Disks Destroyed\n- Zero Residual Storage Costs"]

    SpotRun --> Trigger
    Trigger --> EvictionEvent
    EvictionEvent --> EvictAction
    EvictAction --> StopDeallocate
    EvictAction --> DeleteVM
```

#### The 30-Second Warning Window
When Microsoft requires the physical host capacity for standard Pay-As-You-Go workloads, Azure issues an **Azure Scheduled Event** notification:
* Applications can poll the local Azure Instance Metadata Service (IMDS) at `http://169.254.169.254/metadata/scheduledevents?api-version=2020-07-01`.
* The workload is granted exactly **30 seconds** to save in-flight transaction logs, drain active user sessions, and gracefully shut down before hypervisor eviction.

*Read more in [[Reference Notes/13-104-09_administer_azure_virtual_machines.md#1-azure-virtual-machine-architecture--sizing-skus]]*
