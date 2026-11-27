---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure PaaS Compute, App Services, and Containers]]"
sub_type: pitfall
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/app-service
  - azure/paas
  - azure/deployment-slots
  - azure/pitfall
---

# Azure App Services - App Service Plan Density, Deployment Slot Warm-Up, and Swap Pitfalls

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure PaaS Compute, App Services, and Containers]] > **App Service Plan Density, Deployment Slot Warm-Up, and Swap Pitfalls**

---

## 📑 App Service Architecture: The Compute Sizing Model

In Azure App Services, billing and compute boundaries are governed exclusively by the **App Service Plan (ASP)**, not by individual Web Apps:

```mermaid
flowchart TD
    subgraph PlanBoundary ["App Service Plan: Standard_S2 (2 vCPU, 7GB RAM)"]
        direction TB
        App1["WebApp: Storefront API (High Traffic)"]
        App2["WebApp: Admin Portal (Low Traffic)"]
        Slot1["WebApp: Storefront [staging slot] (Active Container)"]
    end

    App1 --> SharedResource["Shared Host CPU & RAM Limits"]
    App2 --> SharedResource
    Slot1 --> SharedResource
```

> [!CAUTION]
> **The Staging Slot Capacity Tax:** Deployment slots are **NOT** free simulated environments! Each slot is a live, running container process sharing the exact same CPU cores and RAM allocated to the App Service Plan. If an ASP is running at 75% memory capacity, deploying a memory-heavy staging slot will drive the plan into memory exhaustion, triggering out-of-memory restarts across all production apps!

---

### 1. The Deployment Slot Swap Sequence
When initiating a slot swap (e.g. from `staging` to `production`):
1. **Configuration Application:** Azure applies target slot settings to the source instance.
2. **Warm-Up Phase:** Azure sends HTTP requests to the source slot's root URL (or a custom configured path via `applicationInitialization`) to trigger Just-In-Time (JIT) compilation, load caches, and establish database connection pools.
3. **VIP Routing Swap:** Only after the warm-up requests return an HTTP 200–299 status code does the Azure frontend router update routing rules to redirect production traffic to the newly warmed-up worker instance.
4. **Zero-Downtime Guarantee:** Traffic cutover occurs at the load balancer layer without dropping TCP connections or terminating active client requests.

---

### 2. Sticky vs Swapped Configuration Settings
Understanding which settings swap and which remain pinned to a slot is essential to preventing catastrophic outages:

| Setting Type | Swapped (Moves with Code) | Sticky (Pinned to Specific Slot) |
| :--- | :--- | :--- |
| **Settings That Follow Code** | - Runtime framework version<br>- Handler mappings<br>- WebSockets toggles<br>- General application settings (unless marked sticky) | - **Database Connection Strings** (marked as slot setting)<br>- **Custom Domain Names** (`api.mycompany.com`)<br>- **TLS/SSL Certificates**<br>- Scale-out autoscale rules |
| **The Catastrophic Bug** | Forgetting to mark staging database connection strings as a **Deployment Slot Setting**! | If left unmarked, swapping staging to production swaps the staging database string into production, causing live customers to write orders to the staging test database! |

```bash
# Mark a database connection string as sticky to the staging slot
az webapp config connection-string set \
  --resource-group "rg-production-apps" \
  --name "storefront-api" \
  --slot "staging" \
  --slot-settings \
  --connection-string-type "SQLAzure" \
  --settings DB_CONN="Server=tcp:staging-sql.database.windows.net..."
```

*Read more in [[Reference Notes/13-104-10_administer_paas_compute_options.md#1-azure-app-services-architecture--deployment-slots]]*
