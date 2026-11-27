---
obsidianUIMode: preview
class: landing-note
tier: main-note
role: infra
domains:
  - "azure"
  - "monitoring"
  - "finops"
related_concepts:
  - "[[Azure Resource Governance and Access Control]]"
  - "[[Azure Virtual Machines and Compute Infrastructure]]"
against:
  - "[[AWS CloudWatch and Observability Architecture]]"
reference_guides:
  - "[[Reference Notes/13-104-12_administer_monitoring.md]]"
  - "[[Reference Notes/13-7_azure_management_monitoring_and_deployment_tooling.md]]"
tags:
  - azure/monitoring
  - azure/log-analytics
  - azure/kql
  - azure/finops
  - status/completed
---

# Azure Monitoring, Observability, and Log Analytics

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Azure > **Azure Monitoring, Observability, and Log Analytics**

---

## 🎯 Purpose (Why it is used)
Operating large-scale distributed cloud systems without deep telemetry results in prolonged outages, unmonitored security intrusions, and catastrophic financial billing sprawl. **Azure Monitor and FinOps Governance** establishes a single, comprehensive telemetry platform that ingests, correlates, analyzes, and acts on operational metrics, system logs, security events, and cost spikes across all Azure subscriptions, hybrid datacenters (via Azure Arc), and multi-cloud environments.

---

## ⚙️ Functionality (What it is doing)
Azure Observability is architected around two core data stores:
1. **Metrics Store:** Lightweight, numerical time-series database optimized for near-real-time performance monitoring (sampling every 1 minute) and triggering immediate autoscale rules or metric alert thresholds.
2. **Logs Store (Log Analytics Workspace):** Massively parallel, schema-on-read analytical repository powered by the **Kusto Query Language (KQL)**. Ingests structured and unstructured logs across:
   - **Activity Logs:** Subscription-level audit trail documenting who did what, when, and where across the Azure Resource Manager (ARM) control plane (e.g., creating VMs, modifying firewalls, deleting databases). Retained for 90 days for free.
   - **Resource Logs (Diagnostic Settings):** Data plane logs emitted by individual services (e.g., Key Vault access logs, NSG flow logs, App Service HTTP logs, Azure SQL queries).
   - **Guest OS Logs (Azure Monitor Agent - AMA):** Collects Windows Event Logs, Linux Syslog, and system performance counters defined via declarative **Data Collection Rules (DCR)**.
3. **Automated Incident Response:** Connects alerts to **Action Groups** (SMS, email, voice, Webhooks, Logic Apps, Azure Functions, ITSM ServiceNow connectors) and **Alert Processing Rules** (applying maintenance suppressions).
4. **FinOps & Cost Management:** Tracks spending across management groups and tags, enforces multi-threshold budgets (e.g. at 50% actual, 80% actual, 100% forecasted), and automates reservations and savings plan optimization.

```
+─────────────────────────────────────────────────────────────────────────────+
|                    AZURE MONITOR OBSERVABILITY ENGINE                       |
|                                                                             |
|   +───────────────────────────+             +───────────────────────────+   |
|   |       METRICS STORE       |             |     LOGS STORE (KQL)      |   |
|   |  - Real-time time series  |             |  - Log Analytics Workspaces|  |
|   |  - CPU%, IOPS, Disk Queue |             |  - Activity & Resource Logs|  |
|   |  - Sub-minute Alerting    |             |  - Guest OS Syslog & Events|  |
|   +─────────────┬─────────────+             +─────────────┬─────────────+   |
|                 │                                         │                 |
|                 ▼                                         ▼                 |
|   +─────────────────────────────────────────────────────────────────────+   |
|   | Alerting & Automation Engine: Action Groups + ITSM ServiceNow + KQL |   |
|   +─────────────────────────────────────────────────────────────────────+   |
+─────────────────────────────────────────────────────────────────────────────+
```

---

## 🏛️ Architectural Context (How it fits in the architecture)
* **Ingestion Plane:** Uses the unified **Azure Monitor Agent (AMA)** and **Data Collection Rules (DCR)** to filter logs at the source, eliminating legacy MMA/OMS agents and reducing log ingestion billing.
* **Security Plane:** Feeds directly into **Microsoft Sentinel** (Cloud-Native SIEM/SOAR) and **Microsoft Defender for Cloud** (CSPM) for advanced threat hunting and anomaly detection.
* **FinOps Plane:** Evaluated continuously by **Azure Cost Management & Billing**, firing automated webhook actions to scale down non-production resources when budget thresholds are breached.

---

## 🧩 Problem Solver (What problem it solves)
* **Eliminates Reactive Outage Discovery:** Proactively detects CPU degradation, memory pressure, and HTTP 5xx spikes before end-users report failures.
* **Guarantees Unalterable Audit Compliance:** Activity logs record every administrative command; forwarding them to an immutable Log Analytics Workspace satisfies SOC 2, HIPAA, and ISO 27001 regulatory auditing requirements.
* **Eliminates End-of-Month Bill Shock:** Multi-threshold forecasted budgets notify engineering managers *before* budget overrun occurs, preventing runaway compute billing.

---

## 🟢 Operational Impact (What will happen with it operating)
* Operations teams diagnose complex cross-tier network and database failures in seconds using interactive KQL queries and Azure Monitor Workbooks.
* Maintenance windows automatically suppress alert floods using Alert Processing Rules without disabling monitoring sensors.
* Organizations optimize cloud spend by right-sizing idle VMs and purchasing 1-year or 3-year Azure Reservations for predictable baseline workloads.

---

## 🔴 Failure Impact (What will happen without it)
* **Silent Host Failures:** VMs running out of disk space or crashing fail silently without notifying on-call engineers.
* **Runaway Telemetry Ingestion Invoices:** Configuring unthrottled diagnostic settings to ingest every trace and debug log into Log Analytics without DCR filtering can generate unexpected cloud bills exceeding $20,000/month.
* **Unidentified Insider Threat Activity:** Without Activity Log routing and alerting, rogue administrators can delete production resources or exfiltrate databases undetected.

---

## 🔍 Deeper Dive Notes
This table automatically displays all deeper notes, use cases, and pitfalls associated with **Azure Monitoring, Observability, and Log Analytics**.

```dataview
TABLE sub_type AS "Type", tags AS "Tags", source_type AS "Source"
WHERE class = "deeper-dive" AND icontains(string(parent_concept), this.file.name)
SORT file.name ASC
```
