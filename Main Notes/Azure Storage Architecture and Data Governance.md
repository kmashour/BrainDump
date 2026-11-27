---
obsidianUIMode: preview
class: landing-note
tier: main-note
role: infra
domains:
  - "azure"
  - "storage"
related_concepts:
  - "[[Azure Resource Governance and Access Control]]"
  - "[[Azure Virtual Networking and Intersite Connectivity]]"
against:
  - "[[AWS S3 Storage Architecture]]"
reference_guides:
  - "[[Reference Notes/13-104-08_administer_azure_storage.md]]"
  - "[[Reference Notes/13-5_azure_storage_services_redundancy_and_migration.md]]"
tags:
  - azure/storage
  - azure/blob
  - azure/data-protection
  - status/completed
---

# Azure Storage Architecture and Data Governance

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Azure > **Azure Storage Architecture and Data Governance**

---

## 🎯 Purpose (Why it is used)
In modern cloud engineering, storage requirements are deeply heterogeneous—spanning ultra-low latency container volumes, scalable web application media, corporate file shares, and multi-petabyte compliance archives. **Azure Storage** provides a massively scalable, software-defined, multi-tenant persistence foundation. It abstracts physical disk arrays into elastic, unified HTTPS endpoints supporting object (Blob), file system (Files), messaging (Queues), and schemaless NoSQL (Tables) services with built-in 256-bit AES encryption at rest and configurable fault-tolerant durability.

---

## ⚙️ Functionality (What it is doing)
Azure Storage operates across four foundational dimensions:
1. **Unified REST Endpoints:** Provisions storage under a globally unique DNS namespace (`https://<account>.blob.core.windows.net`, `file.core.windows.net`, etc.).
2. **Access Tiering & Lifecycle Automation:** Dynamically transitions blobs across temperature tiers (**Hot**, **Cool**, **Cold**, **Archive**) using declarative JSON lifecycle policies evaluating creation, modification, or last-access timestamps.
3. **Dual Authorization Boundary:** Enforces a strict separation between:
   - **Control Plane Access:** Managed by Azure Resource Manager (ARM) and Azure RBAC (e.g. `Microsoft.Storage/storageAccounts/*`).
   - **Data Plane Access:** Governed by either master account keys, Shared Access Signatures (Service SAS, Account SAS, or Entra ID-signed User Delegation SAS), or fine-grained Azure RBAC Data roles (`Storage Blob Data Contributor`, `Storage Blob Data Reader`).
4. **Resilient Redundancy Topologies:** Replicates data synchronously within datacenters (LRS) or across Availability Zones (ZRS), and asynchronously across paired regions (GRS, GZRS) with planned or customer-managed disaster recovery failover.

```
+─────────────────────────────────────────────────────────────────────────────+
|                     AZURE STORAGE UNIFIED ARCHITECTURE                      |
|                                                                             |
|   +─────────────────────────────────────────────────────────────────────+   |
|   |          Storage Account Namespace: https://<account>.*             |   |
|   +───────────────┬──────────────┬──────────────┬───────────────────────+   |
|                   │              │              │                           |
|                   ▼              ▼              ▼                           |
|           +──────────────+ +──────────────+ +──────────────+                |
|           | Azure Blobs  | | Azure Files  | | Queues/Tables|                |
|           | (Containers) | |  (Shares)    | |  (State/Msg) |                |
|           +───────┬──────+ +───────┬──────+ +───────┬──────+                |
|                   │                │                │                       |
|                   ▼                ▼                ▼                       |
|   +─────────────────────────────────────────────────────────────────────+   |
|   | Redundancy Mesh: LRS (11 9s) | ZRS (12 9s) | GRS/GZRS (16 9s)       |   |
|   +─────────────────────────────────────────────────────────────────────+   |
+─────────────────────────────────────────────────────────────────────────────+
```

---

## 🏛️ Architectural Context (How it fits in the architecture)
* **Identity Plane:** Integrates directly with Microsoft Entra ID for passwordless RBAC data operations and audit logging, eliminating hardcoded connection strings.
* **Network Isolation Plane:** Placed behind **Azure Private Endpoints**, restricting storage traffic to private virtual network IP addresses via RFC 1918 subnets and disabling public Internet traversal.
* **Compute Plane:** Serves as the persistent backing store for Azure Virtual Machines (managed OS and data disks), AKS persistent volume claims (via Azure Disk CSI and Azure File CSI drivers), and App Service application binaries.

---

## 🧩 Problem Solver (What problem it solves)
* **Eliminates Physical SAN Hardware Bottlenecks:** Replaces multi-million-dollar physical SAN/NAS appliances with software-defined, zero-maintenance storage pools.
* **Mitigates Cloud Cost Sprawl:** Automatically archives inactive data to the Archive tier (~$0.00099/GB/month), preventing petabyte-scale regulatory logs from running on expensive Hot storage.
* **Guarantees Zero Data Loss during Disasters:** Provides geodistributed data replication across paired regions located 300+ miles apart to withstand total regional catastrophes.

---

## 🟢 Operational Impact (What will happen with it operating)
* Applications achieve sub-millisecond to low-millisecond data read/write latencies over standard HTTPS REST APIs or SMB 3.0/NFS 4.1 mounts.
* Point-in-time restore, container soft delete, and blob versioning provide automated self-healing against human error and ransomware attacks.
* Compliance teams maintain immutable write-once-read-many (WORM) storage locks (legal hold / time-based retention) satisfying financial and healthcare auditing mandates.

---

## 🔴 Failure Impact (What will happen without it)
* **Accidental Master Key Exposure:** Using root storage keys (`AccountKey`) grants full admin rights to all containers without expiry; compromising this key exposes the entire corporate data plane.
* **Rehydration Latency Traps:** Injudiciously moving operational data to the Archive tier renders it offline; retrieving it requires 1 to 15 hours of rehydration, causing major service downtime.
* **Unplanned Failover Data Loss:** Triggering an unplanned customer failover from GRS to the secondary region forces a hard DNS swap, dropping asynchronous replication deltas (RPO) and demoting the storage account permanently to LRS.

---

## 🔍 Deeper Dive Notes
This table automatically displays all deeper notes, use cases, and pitfalls associated with **Azure Storage Architecture and Data Governance**.

```dataview
TABLE sub_type AS "Type", tags AS "Tags", source_type AS "Source"
WHERE class = "deeper-dive" AND icontains(string(parent_concept), this.file.name)
SORT file.name ASC
```
