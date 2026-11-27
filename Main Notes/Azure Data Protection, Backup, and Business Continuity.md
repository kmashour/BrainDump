---
obsidianUIMode: preview
class: landing-note
tier: main-note
role: infra
domains:
  - "azure"
  - "backup"
  - "disaster-recovery"
related_concepts:
  - "[[Azure Virtual Machines and Compute Infrastructure]]"
  - "[[Azure Storage Architecture and Data Governance]]"
against:
  - "[[AWS Backup and Disaster Recovery Architecture]]"
reference_guides:
  - "[[Reference Notes/13-104-11_administer_data_protection.md]]"
  - "[[Reference Notes/13-5_azure_storage_services_redundancy_and_migration.md]]"
tags:
  - azure/data-protection
  - azure/backup
  - azure/asr
  - status/completed
---

# Azure Data Protection, Backup, and Business Continuity

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Azure > **Azure Data Protection, Backup, and Business Continuity**

---

## 🎯 Purpose (Why it is used)
Cloud redundancy (such as LRS, ZRS, or GRS) protects infrastructure against physical hardware failure, but it does **not** protect against accidental deletion, malicious insider destruction, corrupt database transactions, or ransomware encryption—because corrupt data is replicated instantly to all redundant copies. **Azure Data Protection and Business Continuity** establishes point-in-time state recovery and disaster recovery orchestration across workloads, ensuring that enterprises satisfy strict **Recovery Point Objectives (RPO)** and **Recovery Time Objectives (RTO)**.

---

## ⚙️ Functionality (What it is doing)
Business continuity in Azure is built on two primary engines:
1. **Azure Backup & Recovery Services Vault (RSV):**
   - Coordinates agentless application-consistent snapshots for Azure Virtual Machines (via VSS on Windows and fsfreeze scripts on Linux).
   - Manages **Instant Restore** snapshots (retained locally on disk for 1–5 days for near-zero-latency rollbacks) and transfers compressed data blocks to vault storage.
   - Provides granular **File-Level Recovery (FLR)** by mounting temporary iSCSI scripts directly inside the guest OS without restoring the full virtual disk.
   - Enforces **Soft Delete** (retaining deleted backups for 14 days) and Immutable Vault locks preventing ransomware purges.
2. **Azure Site Recovery (ASR):**
   - Delivers continuous block-level data replication across regions (Azure-to-Azure) or from on-premises VMware/Hyper-V into Azure.
   - Orchestrates automated multi-tier failovers via **Recovery Plans** (sequencing database start, application server start, and web frontend start with integrated Azure Automation runbooks).
   - Enables **Test Failover Drills** in isolated virtual networks without impacting live production replication or causing downtime.

```
+─────────────────────────────────────────────────────────────────────────────+
|               AZURE BUSINESS CONTINUITY & DISASTER RECOVERY                 |
|                                                                             |
|   +───────────────────────────+             +───────────────────────────+   |
|   |        AZURE BACKUP       |             |    AZURE SITE RECOVERY    |   |
|   | (Point-in-Time Protection)|             |  (Continuous DR Replica)  |   |
|   +─────────────┬─────────────+             +─────────────┬─────────────+   |
|                 │                                         │                 |
|                 ▼                                         ▼                 |
|   +───────────────────────────+             +───────────────────────────+   |
|   |  Recovery Services Vault  |             | Continuous Block-Level    |   |
|   | - Instant Restore (1-5 d) |             | Replication (RPO Seconds) |   |
|   | - Vault Retention (Years) |             | Non-Disruptive Drills     |   |
|   | - Soft Delete (14 Days)   |             | Multi-Tier Failover Plans |   |
|   +───────────────────────────+             +───────────────────────────+   |
+─────────────────────────────────────────────────────────────────────────────+
```

---

## 🏛️ Architectural Context (How it fits in the architecture)
* **Compute Plane:** Injects the `VMSnapshot` extension into Azure VMs to orchestrate VSS/filesystem freezing and unfreezing during snapshot capture.
* **Storage Plane:** Protects Azure Managed Disks, Azure Files SMB shares, Azure Blob Storage (via operational backup and blob versioning), and Azure SQL Databases.
* **Governance Plane:** Monitored via **Backup Center**, enabling central policy enforcement across multiple subscriptions, regions, and vault instances.

---

## 🧩 Problem Solver (What problem it solves)
* **Eliminates Ransomware Backup Purging:** With Multi-User Authorization (MUA) and Immutable Vaults enabled, malicious actors or rogue administrators cannot delete backups without external Entra ID resource guard authorization.
* **Eliminates Massive Disk Restore Bottlenecks:** Instant Restore allows engineers to boot a VM from an existing snapshot in 90 seconds instead of waiting 6 hours to download 4 TB from cold vault storage.
* **Solves DR Testing Compliance:** Allows financial institutions to execute full disaster recovery failover simulations quarterly in isolated test VNets without dropping live customer transactions.

---

## 🟢 Operational Impact (What will happen with it operating)
* Workloads are automatically backed up daily according to declarative compliance retention schedules (e.g. 30 days daily, 52 weeks weekly, 12 months monthly, 7 years yearly).
* Accidental file deletions on corporate Windows/Linux servers are resolved in minutes using iSCSI file-level mount scripts without provisioning temporary VMs.
* In the event of a catastrophic regional datacenter failure, ASR brings up the secondary region with an RTO under 15 minutes.

---

## 🔴 Failure Impact (What will happen without it)
* **Catastrophic Ransomware Encryption:** Ransomware attacking host operating systems encrypts live files, which are immediately synchronized across storage redundancy copies; without backups, data recovery is impossible.
* **Backup Soft Delete Bypass:** If soft delete is disabled, a compromised administrative account can wipe the entire Recovery Services Vault in seconds, destroying the organization's recovery capability.
* **Production Downtime from Live DR Tests:** Attempting disaster recovery testing without ASR test failover mechanisms forces live production traffic interruption.

---

## 🔍 Deeper Dive Notes
This table automatically displays all deeper notes, use cases, and pitfalls associated with **Azure Data Protection, Backup, and Business Continuity**.

```dataview
TABLE sub_type AS "Type", tags AS "Tags", source_type AS "Source"
WHERE class = "deeper-dive" AND icontains(string(parent_concept), this.file.name)
SORT file.name ASC
```
