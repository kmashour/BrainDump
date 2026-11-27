---
obsidianUIMode: preview
class: landing-note
tier: main-note
role: infra
domains:
  - "azure"
  - "compute"
  - "linux"
related_concepts:
  - "[[Azure Virtual Networking and Intersite Connectivity]]"
  - "[[Linux Operating System Architecture and Kernel Mechanics]]"
against:
  - "[[AWS EC2 Instance Architecture]]"
reference_guides:
  - "[[Reference Notes/13-104-09_administer_azure_virtual_machines.md]]"
  - "[[Reference Notes/13-3_azure_compute_services_and_workload_paradigms.md]]"
tags:
  - azure/compute
  - azure/vm
  - azure/vmss
  - status/completed
---

# Azure Virtual Machines and Compute Infrastructure

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Azure > **Azure Virtual Machines and Compute Infrastructure**

---

## 🎯 Purpose (Why it is used)
Enterprise systems require flexible, on-demand compute infrastructure capable of running legacy monoliths, multi-tier databases, and scalable distributed clusters without owning or maintaining physical servers. **Azure Virtual Machines (IaaS)** provides isolated, software-defined computing instances running on physical Microsoft datacenter blades managed by the Azure Hyper-V hypervisor. It delivers full administrative control over the guest operating system, kernel configurations, attached block storage, and network interface cards.

---

## ⚙️ Functionality (What it is doing)
Azure Compute infrastructure operates across five primary layers:
1. **Hypervisor Slicing & SKU Families:** Partitions physical CPU cores, NUMA nodes, and memory across specialized series: General Purpose (`D-series`), Compute Optimized (`F-series`), Memory Optimized (`E-series`), and GPU-accelerated (`NC/ND-series`).
2. **Managed Block Storage (Azure Managed Disks):** Decouples VM compute from persistent disk storage using software-defined virtual page blobs across Standard HDD, Standard SSD, Premium SSD (v1/v2), and Ultra Disk tiers.
3. **High Availability & Fault Isolation:** Spans instances across hardware Fault Domains (FD) and Update Domains (UD) using Availability Sets, or isolates workloads across physically independent power, cooling, and network facilities using **Availability Zones (1, 2, 3)** (99.99% SLA).
4. **Elastic Horizontal Scaling (VMSS):** Azure Virtual Machine Scale Sets orchestrate automated scaling out/in of identical VM instances based on CPU utilization, custom metrics, or schedules.
5. **Zero-Trust Administrative Access:** Leverages **Azure Bastion** for browser-based TLS (port 443) RDP/SSH connectivity, completely eliminating public IP addresses from management ports (22 and 3389).

```
+─────────────────────────────────────────────────────────────────────────────+
|                    AZURE COMPUTE TOPOLOGY & RESILIENCY                      |
|                                                                             |
|   +─────────────────────────────────────────────────────────────────────+   |
|   |         Azure Region (e.g. East US) - 99.99% Zonal SLA              |   |
|   +──────────────────┬──────────────────┬───────────────────────────────+   |
|                      │                  │                                   |
|                      ▼                  ▼                                   |
|             +─────────────────+  +─────────────────+                        |
|             | Availability Z1 |  | Availability Z2 |                        |
|             | [VM Instance 1] |  | [VM Instance 2] |                        |
|             | Premium SSD OS  |  | Premium SSD OS  |                        |
|             | ReadOnly Cache  |  | ReadOnly Cache  |                        |
|             +────────┬────────+  +────────┬────────+                        |
|                      │                    │                                 |
|                      ▼                    ▼                                 |
|   +─────────────────────────────────────────────────────────────────────+   |
|   |          Virtual Machine Scale Set (VMSS) Autoscaling Plane         |   |
|   +─────────────────────────────────────────────────────────────────────+   |
+─────────────────────────────────────────────────────────────────────────────+
```

---

## 🏛️ Architectural Context (How it fits in the architecture)
* **Networking Plane:** Attaches to virtual networks via **Virtual Network Interfaces (vNICs)**, inheriting subnet NSG security rules, Private DNS configurations, and Accelerated Networking SR-IOV datapaths.
* **Storage Plane:** Binds to Azure Managed Disks for persistent storage and the host node's physical NVMe/SSD for volatile temporary scratch storage (`/dev/sdb` or `D:\pagefile.sys`).
* **Governance Plane:** Governed by Azure Policy (enforcing allowed VM sizes, disk encryption at host, and mandatory backup tags) and RBAC role assignments.

---

## 🧩 Problem Solver (What problem it solves)
* **Eliminates Datacenter Maintenance Downtime:** Availability Sets and Availability Zones ensure that when Microsoft updates physical host hypervisors, redundant workload instances remain online.
* **Mitigates Disk IOPS Bottlenecks:** Utilizes VM host-level SSD caching (**ReadOnly** and **ReadWrite**) to serve hot disk reads directly from the physical blade's cache without incurring network latency to remote Azure Storage clusters.
* **Cuts Development Compute Costs:** Spot Virtual Machines allow organizations to purchase unused Azure cloud capacity at up to a 90% discount, automatically handling evictions via scheduled events.

---

## 🟢 Operational Impact (What will happen with it operating)
* Workloads execute with predictable, dedicated CPU clock cycles and memory throughput.
* Critical Linux and Windows applications benefit from automated patching, serial console kernel diagnostics, and run-command remote scripting.
* Scale sets automatically absorb unexpected traffic surges by provisioning additional instances and registering them behind Azure Load Balancers in minutes.

---

## 🔴 Failure Impact (What will happen without it)
* **Resizing Cluster Allocation Failures:** Resizing a VM to a series not supported by the underlying physical hardware cluster fails with an `AllocationFailed` error unless the VM is completely deallocated first.
* **Temporary Disk Data Loss:** Storing application databases or persistent files on the temporary drive (`D:\` on Windows or `/mnt` on Linux) results in **permanent, irreversible data loss** when the VM restarts or relocates to another host.
* **Database Corruption via Incorrect Caching:** Enabling `ReadWrite` host caching on transactional SQL log disks causes database corruption during sudden host crashes due to uncommitted write buffers.

---

## 🔍 Deeper Dive Notes
This table automatically displays all deeper notes, use cases, and pitfalls associated with **Azure Virtual Machines and Compute Infrastructure**.

```dataview
TABLE sub_type AS "Type", tags AS "Tags", source_type AS "Source"
WHERE class = "deeper-dive" AND icontains(string(parent_concept), this.file.name)
SORT file.name ASC
```
