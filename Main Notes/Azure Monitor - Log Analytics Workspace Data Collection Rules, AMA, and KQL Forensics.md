---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure Monitoring, Observability, and Log Analytics]]"
sub_type: core-concept
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-rule-overview"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/monitoring
  - azure/log-analytics
  - azure/kql
  - azure/ama
---

# Azure Monitor - Log Analytics Workspace Data Collection Rules, AMA, and KQL Forensics

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure Monitoring, Observability, and Log Analytics]] > **Log Analytics Workspace Data Collection Rules, AMA, and KQL Forensics**

---

## 📑 Telemetry Architecture: Data Collection Rules (DCR) & AMA

Historically, monitoring guest virtual machines in Azure required installing disparate agents (Log Analytics MMA agent, Diagnostics WAD/LAD agent, Dependency Agent). These legacy agents collected bloated, unfiltered log streams that bloated ingestion bills.

The **Azure Monitor Agent (AMA)** consolidates monitoring into a single unified binary managed entirely by **Data Collection Rules (DCR)**:

```mermaid
flowchart TD
    subgraph HostNode ["Virtual Machine (Guest OS)"]
        direction TB
        AppLogs["Application / Security / Syslog Streams"]
        AMA["Azure Monitor Agent (AMA)"]
        DCR["Data Collection Rule (DCR)\n- Local XPath & Syslog Filtering\n- Source Transformation (KQL at Ingestion)"]
        AppLogs --> AMA
        AMA --> DCR
    end

    subgraph CentralAnalytics ["Log Analytics Workspace (Central)"]
        direction TB
        LAW["Filtered Tables (SecurityEvent, Syslog, Perf)"]
        KQL["KQL Query & Threat Forensics Engine"]
        LAW --> KQL
    end

    DCR -->|"Streams Only Filtered Events"| LAW
```

* **Filter at the Source:** A DCR configures XPath filters (on Windows) or syslog facilities (on Linux) directly on the host VM before transmission. Unnecessary informational events are discarded locally, saving up to 60% in cloud log ingestion costs!
* **Multi-Homing Support:** A single VM can stream performance metrics to an IT operations workspace while streaming security logs to a central corporate SecOps workspace.

---

### 1. Essential KQL Diagnostic & Forensics Recipes

The Kusto Query Language (KQL) provides high-performance data mining across millions of log records in seconds:

#### Query 1: Detect Stopped/Deallocated Production VMs (Activity Log)
```kusto
AzureActivity
| where TimeGenerated >= ago(24h)
| where OperationNameValue has "deallocate" and ActivityStatusValue == "Success"
| project TimeGenerated, ResourceGroup, Caller, OperationNameValue, ActivitySubstatusValue
| order by TimeGenerated desc
```

#### Query 2: Hunt Failed User Logins Across Linux & Windows Workloads
```kusto
// Windows Security Event 4625 (An account failed to log on)
SecurityEvent
| where TimeGenerated >= ago(12h)
| where EventID == 4625
| summarize FailedAttempts = count() by Account, IpAddress, bin(TimeGenerated, 1h)
| where FailedAttempts > 5
| order by FailedAttempts desc
```

#### Query 3: Identify Virtual Machines Under Severe Memory Pressure
```kusto
Perf
| where TimeGenerated >= ago(4h)
| where ObjectName == "Memory" and CounterName == "% Committed Bytes In Use"
| summarize AvgMemoryPercent = avg(CounterValue) by Computer, bin(TimeGenerated, 15m)
| where AvgMemoryPercent > 85
| render timechart
```

*Read more in [[Reference Notes/13-104-12_administer_monitoring.md#2-azure-monitor-logs-kql-queries--workbooks]]*
