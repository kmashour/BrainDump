---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Storage Architecture and Data Governance]]"
sub_type: architecture
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/storage
  - azure/redundancy
  - azure/disaster-recovery
---

# Azure Storage - Redundancy Topologies, LRS to GZRS Replication, and Regional Failovers

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Storage Architecture and Data Governance]] > **Redundancy Topologies, LRS to GZRS Replication, and Regional Failovers**

---

## 📑 Redundancy Topologies & Data Durability

Azure Storage automatically replicates all data objects across independent hardware nodes to ensure zero downtime from physical disk, rack, server, or facility failures:

| Redundancy Model | Copies | Spatial Distribution | Replication Type | Durability SLA | Zonal Outage Resilient? | Regional Outage Resilient? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **LRS (Locally Redundant)** | 3 | Single physical datacenter cluster | Synchronous | at least 11 nines ($99.999999999\%$) | ❌ No | ❌ No |
| **ZRS (Zone-Redundant)** | 3 | 3 separate Availability Zones in primary region | Synchronous | at least 12 nines ($99.9999999999\%$) | ✅ Yes | ❌ No |
| **GRS (Geo-Redundant)** | 6 | LRS in primary + LRS in secondary region | Async to secondary | at least 16 nines ($99.99999999999999\%$) | ❌ No | ✅ Yes |
| **GZRS (Geo-Zone-Redundant)**| 6 | ZRS in primary + LRS in secondary region | Async to secondary | at least 16 nines ($99.99999999999999\%$) | ✅ Yes | ✅ Yes |

---

### 1. Read-Access Geo-Redundant Storage (RA-GRS / RA-GZRS)
Standard GRS replicates data asynchronously to a paired secondary region located 300+ miles away, but the secondary region remains completely invisible and inaccessible unless a failover occurs.
* **RA-GRS / RA-GZRS:** Provides a secondary read-only HTTP endpoint:
  - Primary URL: `https://myaccount.blob.core.windows.net` (Read/Write)
  - Secondary URL: `https://myaccount-secondary.blob.core.windows.net` (Read-Only)
* **Replication Lag (Last Sync Time):** Because cross-region replication is asynchronous, the secondary endpoint lags slightly behind the primary. Querying `LastSyncTime` exposes the current Recovery Point Objective (RPO) delay.

---

### 2. Customer-Managed Planned vs Unplanned Failover
If the primary region experiences a catastrophic outage or disaster, cluster administrators can initiate a failover:

#### 1. Planned Failover (Zero Data Loss)
* Supported for GRS/GZRS accounts.
* Azure verifies that all replication queues have drained and all data in the primary region has reached the secondary region.
* Primary DNS endpoints swap to point to the secondary datacenter.
* **Result:** **RPO = 0 (Zero Data Loss)**. The storage account redundancy remains GRS/GZRS.

#### 2. Unplanned Failover (Emergency Disaster Recovery)
* Used when the primary region is completely offline or destroyed.
* Azure immediately repoints DNS records to the secondary region without waiting for replication to drain.
* **The Data Loss Warning (RPO):** Any data written to the primary region that had not yet replicated to the secondary is **permanently lost**!
* **The Demotion Trap:** Following an unplanned failover, the secondary region becomes the new primary, and the account is **automatically demoted to Locally Redundant Storage (LRS)**! You must manually reconfigure GRS/GZRS to restore geo-redundancy.

```bash
# Check the last synchronization timestamp before initiating failover
az storage account show \
  --name "prodbackupstorage" \
  --query "geoReplicationStats"

# Trigger customer-managed failover
az storage account failover \
  --name "prodbackupstorage" \
  --yes
```

*Read more in [[Reference Notes/13-104-08_administer_azure_storage.md#1-storage-account-kinds-and-redundancy-models]]*
