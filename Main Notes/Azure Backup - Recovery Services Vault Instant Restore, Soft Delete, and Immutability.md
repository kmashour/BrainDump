---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Data Protection, Backup, and Business Continuity]]"
sub_type: core-concept
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/backup/backup-instant-restore-capability"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/backup
  - azure/data-protection
  - azure/security
  - azure/rsv
---

# Azure Backup - Recovery Services Vault Instant Restore, Soft Delete, and Immutability

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Data Protection, Backup, and Business Continuity]] > **Recovery Services Vault Instant Restore, Soft Delete, and Immutability**

---

## 📑 The Dual-Tier Backup Storage Architecture

Azure Backup for Virtual Machines operates across two distinct physical storage tiers:

```mermaid
flowchart TD
    VM["Azure Virtual Machine (Managed Disks)"]
    Snap["Snapshot Tier (Instant Restore: 1 to 5 Days)\n- Local Disk Snapshots on VM Storage\n- Restores in < 2 Minutes\n- Standard Snapshot Disk Billing"]
    Vault["Vault Storage Tier (Recovery Services Vault)\n- Compressed, Deduplicated Data Blocks\n- Long-Term Retention (Months / Years)\n- Cheaper per-GB Storage Pricing"]

    VM -->|"1. Point-in-time Snapshot"| Snap
    Snap -->|"2. Async Transfer (Background)"| Vault
```

1. **Snapshot Tier (Instant Restore):** 
   - Retained locally alongside the VM disks for **1 to 5 days** (default: 2 days).
   - Because the snapshot resides on the local storage cluster, restoring a VM or disk occurs in **under two minutes** without copying data across network boundaries.
2. **Vault Storage Tier:**
   - Background processes compress and transfer incremental data blocks into the vault.
   - Designed for cost-effective long-term retention (e.g., 365 daily, 52 weekly, 7 annual recovery points).

---

### 1. File-Level Recovery (FLR) iSCSI Mechanics
When an administrator only needs to recover a single corrupted file or spreadsheet rather than restoring a 2 TB disk:
1. Azure Backup generates a point-in-time snapshot of the target recovery point in the vault.
2. Azure exposes the snapshot as an ephemeral **iSCSI target** and generates a downloadable shell script (PowerShell `.ps1` on Windows or bash `.sh` on Linux) containing a temporary cryptographic passphrase.
3. The admin runs the script directly on any machine with network access: the script initiates an outbound iSCSI connection to Azure, mounts the backup volume as a local drive (e.g. `E:\`), allowing the admin to copy the required file.
4. After copying the file, unmounting the drive automatically terminates the iSCSI session. **No temporary VM or disk restore fees are incurred!**

---

### 2. Ransomware Defenses: Soft Delete & Immutable Vaults

#### Soft Delete for Backups (14-Day Safety Net)
When an administrator (or an attacker with compromised credentials) deletes a backup item from a Recovery Services Vault:
* The backup data is **NOT destroyed immediately**.
* The item transitions to a **Soft Deleted** state and is retained for **14 additional days at no extra cost**.
* During this 14-day window, an alert notification is dispatched to subscription administrators, and the backup can be instantly undeleted (`Undelete` action) with zero data loss.

#### Immutable Vaults & Multi-User Authorization (MUA)
* **Immutable Vaults:** Configures WORM (Write Once, Read Many) compliance. Once locked, **neither subscription owners nor Microsoft support can disable immutability or delete recovery points** before their scheduled expiration date.
* **Multi-User Authorization (MUA):** Connects destructive backup operations (deleting backups, disabling soft delete, or altering retention policies) to an **Azure Resource Guard** stored in an isolated, separate Microsoft Entra ID tenant. Even if a threat actor gains full Owner rights to the production subscription, they cannot delete backups without credentials to the external Resource Guard tenant!

*Read more in [[Reference Notes/13-104-11_administer_data_protection.md#1-azure-backup-architecture--recovery-services-vault-rsv]]*
