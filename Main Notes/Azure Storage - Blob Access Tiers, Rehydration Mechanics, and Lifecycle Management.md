---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Storage Architecture and Data Governance]]"
sub_type: core-concept
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/storage
  - azure/blob
  - azure/lifecycle-management
---

# Azure Storage - Blob Access Tiers, Rehydration Mechanics, and Lifecycle Management

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Storage Architecture and Data Governance]] > **Blob Access Tiers, Rehydration Mechanics, and Lifecycle Management**

---

## 📑 Blob Storage Temperature Tiers & Economics

Azure Blob Storage optimizes expenditure by partitioning object storage into four distinct temperature tiers:

| Access Tier | Availability SLA | Relative Storage Cost | Relative Access Cost | Minimum Retention Period | Rehydration Required? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hot** | 99.9% | Highest (~$0.018/GB) | Lowest | None | No (Immediate/Online) |
| **Cool** | 99.0% | Lower (~$0.010/GB) | Higher | 30 days | No (Immediate/Online) |
| **Cold** | 99.0% | Very Low (~$0.0036/GB)| Very High | 90 days | No (Immediate/Online) |
| **Archive** | Offline | Lowest (~$0.00099/GB) | Highest | 180 days | **Yes (Offline: 1 to 15 hrs)** |

---

### 1. The Rehydration Architecture & Priority Levels
The **Archive tier** is completely offline. Any attempt to directly read, stream, or download an archived blob via HTTP GET returns an immediate error:
`409 (Conflict): BlobArchived - This operation is not permitted on an archived blob.`

To read an archived blob, you must **rehydrate** it back to an online tier (Hot or Cool) using one of two methods:
1. **Change Tier (In-Place Rehydration):** Modifies the blob's metadata tier property. The blob remains in Archive until rehydration completes, at which point it switches to Hot/Cool.
2. **Copy Blob (Copy Rehydration):** Issues an asynchronous copy operation (`az storage blob copy start`) specifying a new destination blob name in an online tier. The original archived blob remains untouched in Archive.

#### Rehydration Priority Modes
* **Standard Priority (Default):** Rehydrates within **15 hours**. Optimal for non-urgent audit discovery or batch data analytics.
* **High Priority:** Rehydrates objects under 10 GB in **under 1 hour**, but incurs significantly higher transaction costs.

---

### 2. Automated Lifecycle Management Policies
Lifecycle management executes daily as an Azure-managed background rule engine, evaluating JSON rules against blob metadata:
* **Rule Triggers:** Evaluates `daysAfterModificationGreaterThan`, `daysAfterCreationGreaterThan`, or `daysAfterLastAccessTimeGreaterThan`.
* **Action Types:** `tierToCool`, `tierToCold`, `tierToArchive`, and `delete`.
* **Early Deletion Penalty Trap:** Deleting or transitioning a Cool blob before 30 days, a Cold blob before 90 days, or an Archive blob before 180 days incurs a pro-rated early deletion charge for the remaining balance of days!

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "archiveAndPurgeLogs",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": [ "blockBlob" ],
          "prefixMatch": [ "system-logs/" ]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": { "daysAfterModificationGreaterThan": 30 },
            "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
            "delete": { "daysAfterModificationGreaterThan": 2555 }
          }
        }
      }
    }
  ]
}
```

*Read more in [[Reference Notes/13-104-08_administer_azure_storage.md#2-blob-storage-architecture-access-tiers--rehydration]]*
