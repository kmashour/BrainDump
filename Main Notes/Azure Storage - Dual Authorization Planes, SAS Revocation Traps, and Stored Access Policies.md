---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Storage Architecture and Data Governance]]"
sub_type: pitfall
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/storage
  - azure/security
  - azure/sas
  - azure/rbac
---

# Azure Storage - Dual Authorization Planes, SAS Revocation Traps, and Stored Access Policies

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Storage Architecture and Data Governance]] > **Dual Authorization Planes, SAS Revocation Traps, and Stored Access Policies**

---

## 📑 Control Plane vs Data Plane Authorization Duality

A critical security principle in Azure Storage is the separation between management operations and data access:

```mermaid
flowchart TD
    subgraph ManagementPlane ["1. Control Plane (Azure Resource Manager)"]
        direction TB
        ARM["ARM REST API: Microsoft.Storage/storageAccounts/*"]
        ARMRBAC["Owner, Contributor, Reader (Azure RBAC)"]
        ARM --> ARMRBAC
        ARMRBAC -->|Can provision, configure firewall, list keys| StorageConfig["Storage Resource Configuration"]
    end

    subgraph DataPlane ["2. Data Plane (Storage Service Endpoints)"]
        direction TB
        DataAPI["Blob/File REST API: https://<acct>.blob.core.windows.net"]
        AuthMethod{"Data Access Method"}
        AccountKey["Account Keys (Key 1 / Key 2 - Full Root Power)"]
        DataRBAC["Storage Blob Data Contributor / Reader (Entra ID)"]
        SAS["Shared Access Signature (SAS URI)"]
        
        DataAPI --> AuthMethod
        AuthMethod --> AccountKey
        AuthMethod --> DataRBAC
        AuthMethod --> SAS
    end
```

> [!WARNING]
> **The 'Contributor' Illusion:** Assigning a user the standard Azure RBAC `Contributor` role on a Storage Account does **NOT** grant them permission to read blobs or download files! `Contributor` is a Control Plane role. However, if the Storage Account allows shared key access, a `Contributor` can call `Microsoft.Storage/storageAccounts/listKeys/action` to retrieve the master account keys and bypass all data plane controls.

---

### 1. Shared Access Signature (SAS) Architectures
A Shared Access Signature (SAS) is a signed URI granting restricted, time-limited, IP-bounded access to storage resources without exposing account keys:

1. **User Delegation SAS (Zero Trust Recommended):** Signed using Microsoft Entra ID credentials. It relies on the caller's Entra ID RBAC permissions. If the user's Entra ID account is disabled or their role revoked, the SAS token is **instantly invalidated**.
2. **Service SAS:** Grants access to a specific resource (a single container or blob), signed with storage account key 1 or 2.
3. **Account SAS:** Grants access to multiple services (Blobs, Files, Queues, Tables) across the account, signed with storage account key 1 or 2.

---

### 2. The Ad-Hoc SAS Revocation Trap & Stored Access Policies
When you generate an **ad-hoc Service SAS or Account SAS** (directly signed with account keys without an associated policy):
* **The Immutability Trap:** Once generated and distributed to clients, **an ad-hoc SAS CANNOT be revoked or modified** before its expiry time (`se=...`).
* **The Catastrophic Remediation:** The *only* way to invalidate an ad-hoc SAS that has been leaked or compromised is to **regenerate the master Storage Account Key** used to sign it. Regenerating that key immediately breaks every single application, backup agent, and script relying on that key across the entire organization!

#### The Enterprise Solution: Stored Access Policies (SAP)
To retain revocation power over Service SAS tokens without breaking master account keys, you MUST bind the SAS to a **Stored Access Policy (SAP)** defined on the container or file share:
```bash
# 1. Create a Stored Access Policy on the container
az storage container policy create \
  --account-name "corpfinancestorage" \
  --container-name "invoices" \
  --name "VendorAuditPolicy2026" \
  --permissions "r" \
  --start "2026-11-27T00:00:00Z" \
  --expiry "2026-12-31T23:59:59Z"

# 2. Generate a Service SAS tied to that policy
az storage container generate-sas \
  --account-name "corpfinancestorage" \
  --name "invoices" \
  --policy-name "VendorAuditPolicy2026"

# 3. Emergency Revocation: Simply delete or expire the policy!
# The SAS is instantly invalidated WITHOUT touching master storage keys!
az storage container policy delete \
  --account-name "corpfinancestorage" \
  --container-name "invoices" \
  --name "VendorAuditPolicy2026"
```

*Read more in [[Reference Notes/13-104-08_administer_azure_storage.md#4-azure-storage-security-shared-access-signatures-sas--rbac]]*
