---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Virtual Machines and Compute Infrastructure]]"
sub_type: core-concept
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/virtual-machines/caching"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/compute
  - azure/disks
  - azure/caching
  - azure/performance
---

# Azure Compute - Host Disk Caching Rules, Ephemeral OS Disks, and Bursting Architecture

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Virtual Machines and Compute Infrastructure]] > **Host Disk Caching Rules, Ephemeral OS Disks, and Bursting Architecture**

---

## 📑 Azure Host Disk Caching Mechanics

When an Azure VM accesses an attached Managed Disk, traffic traverses the internal datacenter network to the Azure Storage backend. To eliminate network latency and maximize IOPS, Azure leverages the physical hypervisor blade's local SSD storage as a fast cache layer:

| Caching Mode | Data Flow Mechanics | Best Use Case | Risk / Pitfall |
| :--- | :--- | :--- | :--- |
| **None** | All reads and writes bypass local host SSD and travel directly to Azure Storage. | **Transactional Database Log Disks** (SQL `.ldf`, Oracle redo logs, MongoDB write-ahead logs). | Higher latency for repetitive reads. |
| **ReadOnly** | Reads are cached on local host SSD; writes bypass cache to remote storage. | **OS Disks & Read-Heavy Database Data Files** (SQL `.mdf`, web server static assets). | None (writes are always safely committed to durable storage). |
| **ReadWrite** | Both reads and writes are staged in local host SSD cache before remote commit. | Legacy desktop applications, batch processing, development workloads. | **Severe Corruption Hazard:** Uncommitted writes in cache can be lost if host physical hardware crashes. Never use for DB logs! |

```mermaid
flowchart LR
    VM["VM Guest OS Engine"]
    HostSSD["Host Blade Local SSD Cache"]
    RemoteStorage["Remote Azure Managed Disk Fabric"]

    VM -->|"Read (Hit: <1ms)"| HostSSD
    VM -->|"Write (ReadOnly Cache)"| RemoteStorage
    VM -->|"Write (ReadWrite: Dirty Buffer)"| HostSSD
    HostSSD -.->|"Async Flush"| RemoteStorage
```

---

### 1. Ephemeral OS Disks
Standard Azure VMs attach a remote Managed Disk for the operating system, paying monthly storage fees and incurring remote storage network round-trips.
* **Architecture:** **Ephemeral OS Disks** are provisioned entirely on the physical host blade's local NVMe/SSD cache storage rather than remote Azure Storage.
* **Benefits:**
  - Zero remote storage billing (OS disk is 100% free!).
  - Sub-millisecond disk read/write latencies.
  - Near-instantaneous VM reimaging and boot times.
* **Trade-Offs:** The OS disk is strictly volatile. If the physical host experiences a hardware failure or the VM is resized/deallocated, the OS state is wiped and restored from the base marketplace image.
* **Production Best Fit:** Stateless web servers, Azure Kubernetes Service (AKS) worker nodes, and VMSS autoscaling pools.

---

### 2. Disk Performance Tiers & On-Demand Bursting
Azure Managed Disks provide throughput boundaries based on size SKUs:
* **Credit-Based Bursting (P1–P20):** Accumulates burst credits during idle periods, allowing disks to surge up to 30x their baseline IOPS (up to 3,500 IOPS and 170 MB/s) for up to 30 consecutive minutes to handle morning OS boots or app startups.
* **On-Demand Bursting (P30+):** Allows disks to burst dynamically without credit accumulation, billing a fixed enablement fee plus consumed burst transaction fees.

*Read more in [[Reference Notes/13-104-09_administer_azure_virtual_machines.md#2-azure-managed-disks-architecture--storage-caching]]*
