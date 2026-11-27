---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Monitoring, Observability, and Log Analytics]]"
sub_type: pitfall
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/cost-management
  - azure/finops
  - azure/governance
  - azure/pitfall
---

# Azure Cost Management - Multi-Threshold Budgets, Savings Plans, and Orphaned Asset Triage

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Monitoring, Observability, and Log Analytics]] > **Multi-Threshold Budgets, Savings Plans, and Orphaned Asset Triage**

---

## 📑 Cloud FinOps Architecture: Proactive vs Reactive Governance

Cloud costs scale dynamically with workload demand. Left ungoverned, sudden traffic surges or developer misconfigurations can exhaust entire quarterly budgets in days:

```mermaid
flowchart TD
    CostEngine["Azure Cost Management Engine"]
    Budget["Monthly Department Budget ($10,000)"]
    
    T1["Threshold 1: 50% Actual ($5,000)\nAction: Email Notification to Team Lead"]
    T2["Threshold 2: 80% Actual ($8,000)\nAction: High-Priority Alert to Engineering Director"]
    T3["Threshold 3: 100% Forecasted ($10,000 by month-end)\nAction: Trigger Webhook to Azure Automation / Logic App"]
    
    CostEngine --> Budget
    Budget --> T1
    Budget --> T2
    Budget --> T3
```

> [!WARNING]
> **The Hard Cap Fallacy:** Azure Cost Management Budgets do **NOT** automatically stop, shut down, or delete running virtual machines when a budget threshold is exceeded! Budgets are purely an alerting and event-triggering mechanism. To enforce a hard shutdown, the budget must trigger an **Action Group** bound to an Azure Automation runbook or Azure Function that executes deallocation scripts.

---

### 1. Cost Optimization: Reservations vs Savings Plans vs Spot

To minimize compute expenditure, Azure provides three commitment models:

| Optimization Mechanism | Commitment Term | Flexibility / Scope | Average Discount | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Azure Reservations** | 1 or 3 Years | Bound to a specific VM size/family within a specific region. | **Up to 72%** | Steady-state baseline infrastructure (e.g. core database servers, domain controllers) that will never change size. |
| **Azure Savings Plans** | 1 or 3 Years | Hourly monetary spend commitment across any VM family, any region, App Services, and Container Apps. | **Up to 65%** | Dynamic enterprise workloads that frequently modernize or switch between VM sizes and container platforms. |
| **Spot Virtual Machines** | None | Ephemeral unallocated capacity; subject to 30-second eviction. | **Up to 90%** | Stateless batch processing, render farms, dev/test environments. |

---

### 2. The Orphaned Resource Billing Leak
When engineers delete a virtual machine via the Azure Portal or CLI (`az vm delete`), by default, **Azure deletes only the VM compute instance**. Ancillary resources attached to the VM remain active in the resource group, silently continuing to bill full monthly charges:

1. **Orphaned Managed OS & Data Disks:** Continue billing per gigabyte of provisioned capacity, even if completely detached from any VM.
2. **Unattached Public IP Addresses:** Azure charges an hourly fee for provisioned Public IPs that are not bound to an active network interface card.
3. **Orphaned Network Interface Cards (NICs):** Accumulate clutter and complicate subnet IP space management.

#### Automated Remediation via Azure CLI
Run this script to immediately identify and audit orphaned disks:
```bash
# Query all managed disks currently unattached (managedBy is null)
az disk list \
  --query "[?managedBy==null].[name, resourceGroup, diskSizeGb, sku.name]" \
  --output table
```

*Read more in [[Reference Notes/13-104-01_course_introduction_and_certification.md#2-azure-cost-management-budgets--finops-mechanics]]*
