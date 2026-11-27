---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Data Protection, Backup, and Business Continuity]]"
sub_type: architecture
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/asr
  - azure/disaster-recovery
  - azure/business-continuity
---

# Azure Site Recovery - Replication Fabrics, Process Servers, and Non-Disruptive Failover Drills

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Data Protection, Backup, and Business Continuity]] > **Replication Fabrics, Process Servers, and Non-Disruptive Failover Drills**

---

## 📑 Azure Site Recovery (ASR) Architecture

Azure Site Recovery (ASR) is a disaster recovery orchestration platform that maintains a live, continuously updated shadow copy of virtual and physical workloads in a secondary target location:

```mermaid
flowchart LR
    subgraph PrimaryRegion ["Primary Region (Live Production)"]
        direction TB
        ProdVM["Production Azure VM (Active)"]
        CacheStorage["Standard Cache Storage Account (Logs)"]
        ProdVM -->|"Continuous Block Delta"| CacheStorage
    end

    subgraph SecondaryRegion ["Secondary Region (Disaster Recovery Target)"]
        direction TB
        ReplicaDisks["Target Managed Disks (Pre-Provisioned)"]
        TargetVNet["Target Virtual Network (DR Isolated)"]
        CacheStorage -->|"Cross-Region Sync"| ReplicaDisks
        ReplicaDisks -.->|"On Failover: VM Spun Up"| TargetVNet
    end
```

---

### 1. The Azure-to-Azure Replication Engine
When protecting native Azure Virtual Machines:
1. **Mobility Service Extension:** Azure injects the Site Recovery extension into the guest OS.
2. **Continuous Delta Staging:** The extension monitors disk writes and streams block-level changes continuously to a **Cache Storage Account** located in the primary region.
3. **Cross-Region Replication:** Azure asynchronously pulls delta logs from the cache account and writes them directly into pre-created replica managed disks in the secondary target region.
4. **Cost Optimization:** **You do not pay for running virtual machines in the target region during steady state!** You only pay for the storage footprint of the replica disks and the ASR license fee. Target VM compute charges only trigger when a failover occurs.

---

### 2. Multi-Tier Recovery Plans & Automated Orchestration
In an enterprise multi-tier application (e.g. Database, App Server, Web Frontend), booting all VMs simultaneously during a disaster results in application crashes because web frontends fail to connect to offline databases.
* **Recovery Plans:** Sequence workloads into deterministic start groups:
  - **Group 1:** Core Infrastructure & Active Directory Domain Controllers.
  - **Group 2:** Database Tier (SQL Server / PostgreSQL).
  - **Group 3:** Application Middleware (App Services / API VMs).
  - **Group 4:** Web Frontend Tier & Load Balancer health checks.
* **Integrated Runbooks:** Automatically invokes Azure Automation PowerShell runbooks to update DNS records, register VMs with traffic managers, or execute database promote scripts.

---

### 3. Non-Disruptive Test Failover Drills
Regulatory mandates require organizations to test their disaster recovery plans periodically. Performing a live failover in production risks data corruption and service interruption.
* **The Test Failover Isolation Guarantee:**
  - ASR provisions a temporary test virtual machine in the target region using a point-in-time recovery point snapshot.
  - The test VM connects to a **designated isolated test Virtual Network (VNet)** that has no peering or routing connectivity to production.
  - **Production Replication Never Stops:** Continuous delta replication between the primary region and secondary replica disks continues uninterrupted!
  - Once validation is complete, running `Clean Up Test Failover` automatically deletes the test VMs and network interfaces with zero trace.

*Read more in [[Reference Notes/13-104-11_administer_data_protection.md#2-azure-site-recovery-asr-architecture--orchestration]]*
