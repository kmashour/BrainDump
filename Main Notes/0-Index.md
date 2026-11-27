---
obsidianUIMode: preview
class: index-note
tier: main-note
tags:
  - kubernetes/main-index
  - azure/main-index
  - linux/main-index
  - obsidian/moc
---

# 🧠 Universal Main Notes Hub: Core Architecture & Concept Graphs

**Breadcrumbs:** [[--Index--|🏠 Root Index]] > **Main Notes Hub**

Welcome to the **Main Notes Hub**, the conceptual navigation center of your Second Brain. While [Reference Notes/](file:///F:/Dump%20one/BrainDump/Reference%20Notes/) contains deep, modular technical reference guides and embedded PoCs, **Main Notes** captures atomic architectural intuition, first-principles mechanics, component placement, and deep-dive comparisons across all engineering domains.

---

## ⚡ Quick Domain Navigation
> [!TIP]
> **Direct Section Anchors:**  
> [🏆 Real Exam & Certification Hubs](#-1-real-exam--certification-navigation-hubs) • [☸️ Kubernetes & Cloud-Native](#-2-kubernetes--cloud-native-architecture) • [☁️ Azure Cloud Architecture](#-3-microsoft-azure-cloud-architecture) • [🐧 Linux OS & Kernel Internals](#-4-linux-os--kernel-internals) • [🔍 Dynamic Vault Explorer](#-5-dynamic-vault-explorer)

---

## 🗺️ Conceptual Landscape Map

```mermaid
flowchart TD
    Hub["Main Notes Central Hub"]
    
    subgraph Exams ["🏆 Certification & Exam Hubs"]
        CKS["CKS Real Exam Hub (16 Scenarios)"]
        CKAD["CKAD Real Exam Hub (20 Scenarios)"]
    end

    subgraph K8s ["☸️ Kubernetes & Cloud-Native Domain"]
        K8sSec["Security & 4Cs (Attack Surface, Hardening)"]
        K8sWorkload["Workload & Resources (Pod Math, cgroups)"]
        K8sNet["Networking & Policies (Segregation, CNI)"]
        K8sID["Identity & Auth (ServiceAccounts, RBAC)"]
        K8sSupply["Supply Chain & Runtime (Artifacts, Falco)"]
    end

    subgraph Azure ["☁️ Microsoft Azure Architecture Domain"]
        AzGov["Governance & Identity (Entra ID, RBAC, Policy)"]
        AzNet["Virtual Networking & Private Link (Hub-Spoke, DNS)"]
        AzStorage["Storage Architecture (Blob, Files, SAS, Redundancy)"]
        AzCompute["Compute & Containers (VMs, VMSS, PaaS, ACI/AKS)"]
        AzOps["Data Protection & Monitoring (ASR, Backup, AMA, FinOps)"]
    end

    subgraph Linux ["🐧 Linux OS & Kernel Foundation"]
        LinuxKernel["Kernel Architecture (CFS, VFS, cgroups, Namespaces)"]
    end

    Hub --> Exams
    Hub --> K8s
    Hub --> Azure
    Hub --> Linux
```

---

## 🏆 1. Real Exam & Certification Navigation Hubs

Dedicated operational battle-plans structured for rapid scenario identification, time management, and exam speed-optimization:

* **[[CKS Real Exam 2026 - Master Curriculum and Question Navigation Hub|🛡️ CKS Real Exam 2026: Master Curriculum & 16-Question Navigation Hub]]**  
  *Scope:* Certified Kubernetes Security Specialist (16 Real-World Scenarios).  
  *Core Focus:* CIS Benchmark auditing, AppArmor/Seccomp, Kyverno/Gatekeeper, Falco eBPF threat hunting, and mTLS segregation.  
  *Playbook:* [Practice Playbook - CKS Exam Hardening and Speed Hacks](../Projects/CKS/Practice%20Playbook%20-%20CKS%20Exam%20Hardening%20and%20Speed%20Hacks.md)

* **[[CKAD Real Exam 2026 - Master Curriculum and Question Navigation Hub|🚀 CKAD Real Exam 2026: Master Curriculum & 20-Question Navigation Hub]]**  
  *Scope:* Certified Kubernetes Application Developer (20 Real-World Scenarios).  
  *Core Focus:* Pod design, Jobs/CronJobs, multi-container patterns, Helm releases, Service networking, and Canary rollouts.  
  *Playbook:* [Real Exam 2026 - 20 Question Simulation Lab Guide](../Projects/CKAD/Real%20Exam%202026%20-%2020%20Question%20Simulation%20Lab%20Guide.md)

---

## ☸️ 2. Kubernetes & Cloud-Native Architecture

Foundational landing notes governing cluster internals, workload isolation, declarative security, and compute math:

### A. Cluster Control Plane & Governance
* **[[Kubernetes Attack Surface and the 4Cs of Cloud Native Security|🛡️ Kubernetes Attack Surface and the 4Cs of Cloud Native Security]]**  
  *Role:* Security Strategy • *Focus:* Cloud, Cluster, Container, Code defense-in-depth hierarchy.  
  *Reference:* [Module 0-7-2: Pod Security Standards & Admission](../Reference%20Notes/0-7-2_pod_security_standards_and_admission.md)
* **[[Kubernetes Cluster Component Hardening and Communication Security|🔒 Kubernetes Cluster Component Hardening and Communication Security]]**  
  *Role:* Control Plane • *Focus:* API Server TLS, etcd peer encryption, and node-to-master mTLS.  
  *Reference:* [Module 0-2-1: Control Plane Core Daemons](../Reference%20Notes/0-2-1_control_plane_and_core_daemons.md)
* **[[Kubernetes Pod Security and Policy Engines|📦 Kubernetes Pod Security and Policy Engines]]**  
  *Role:* Admission Control • *Focus:* Evolution from deprecated PSP to PSA, Gatekeeper, and Kyverno.  
  *Reference:* [Module 0-7-2: Pod Security Standards & Admission](../Reference%20Notes/0-7-2_pod_security_standards_and_admission.md)

### B. Compute Workloads & Kernel Sandboxing
* **[[Kubernetes Pod Resource Management and Allocation Mechanics|⚙️ Kubernetes Pod Resource Management and Allocation Mechanics]]**  
  *Role:* Workload / Scheduling • *Focus:* Two-phase peak math $\max(\text{Init}, \text{Running})$, Native Sidecars, and Requests vs Limits.  
  *References:* [Module 0-3: Node Mechanics & Resource Limits](../Reference%20Notes/0-3_node_mechanics_and_resource_limits.md) • [Module 0-6-1: Pod Lifecycle & Probes](../Reference%20Notes/0-6-1_pod_lifecycle_probes_and_containers.md) • [Module 0-13-1: Scheduling Predicates](../Reference%20Notes/0-13-1_pod_scheduling_predicates_and_scoring.md)
* **[[Kubernetes Workload Security and Container Hardening|🛡️ Kubernetes Workload Security and Container Hardening]]**  
  *Role:* Workload Sandboxing • *Focus:* SecurityContext, `readOnlyRootFilesystem`, `no_new_privs`, and non-root execution.  
  *Reference:* [Module 0-7-9: Workload Kernel Isolation, Seccomp & AppArmor](../Reference%20Notes/0-7-9_workload_kernel_isolation_seccomp_apparmor_and_capabilities.md)
* **[[Kubernetes ServiceAccounts and Workload Identity|👤 Kubernetes ServiceAccounts and Workload Identity]]**  
  *Role:* Identity & Access • *Focus:* Bound ServiceAccount tokens, Projected Volumes, and Cloud IAM federation.  
  *Reference:* [Module 0-7-1: RBAC & ServiceAccounts](../Reference%20Notes/0-7-1_rbac_service_accounts_and_certificates.md)

### C. Traffic Segregation & Runtime Defense
* **[[Kubernetes Network Security and Traffic Segregation|🌐 Kubernetes Network Security and Traffic Segregation]]**  
  *Role:* Networking • *Focus:* Default-deny NetworkPolicies, Ingress/Egress CIDRs, and Service iptables.  
  *References:* [Module 0-7-3: NetworkPolicies](../Reference%20Notes/0-7-3_network_policies_and_traffic_segregation.md) • [Module 0-9-1: Pod & Service Networking](../Reference%20Notes/0-9-1_pod_and_service_networking_iptables_ipvs.md)
* **[[Kubernetes Supply Chain Security and Artifact Integrity|📦 Kubernetes Supply Chain Security and Artifact Integrity]]**  
  *Role:* Supply Chain • *Focus:* Image vulnerability scanning (Trivy), Cosign signature verification, and ImagePolicyWebhook.  
  *Reference:* [Module 0-7-5: Supply Chain Security & ImagePolicyWebhook](../Reference%20Notes/0-7-5_supply_chain_security_and_imagepolicywebhook.md)
* **[[Kubernetes Runtime Security and Threat Forensics|🦅 Kubernetes Runtime Security and Threat Forensics]]**  
  *Role:* Runtime Defense • *Focus:* Falco eBPF kernel event monitoring, suspicious syscall interception, and forensics.  
  *Reference:* [Module 0-7-6: Runtime Security, Falco & Audit Logging](../Reference%20Notes/0-7-6_runtime_security_falco_and_audit_logging.md)

---

## ☁️ 3. Microsoft Azure Cloud Architecture

Comprehensive enterprise architecture covering all 8 operational domains of the Microsoft Azure cloud:

### A. Identity, Governance & Network Fabric
* **[[Microsoft Entra ID and Cloud Workload Identity|🔐 Microsoft Entra ID and Cloud Workload Identity]]**  
  *Role:* Identity Plane • *Focus:* Tenants, Dynamic Groups, PIM, Conditional Access, and Managed Identity OIDC.  
  *Reference:* [Module 13-104-02: Administer Identity](../Reference%20Notes/13-104-02_administer_identity.md)
* **[[Azure Resource Governance and Access Control|☁️ Azure Resource Governance and Access Control]]**  
  *Role:* Management Plane • *Focus:* Management Groups, Subscriptions, Azure Policy, Resource Locks, and RBAC `NotActions`.  
  *Reference:* [Module 13-104-03: Administer Governance & Compliance](../Reference%20Notes/13-104-03_administer_governance_and_compliance.md)
* **[[Azure Virtual Networking and Intersite Connectivity|🌐 Azure Virtual Networking and Intersite Connectivity]]**  
  *Role:* Networking Plane • *Focus:* VNets, Subnet IP reservations, Peering, Gateway Transit, UDRs, and Private Endpoints.  
  *References:* [Module 13-104-05: Virtual Networking](../Reference%20Notes/13-104-05_administer_virtual_networking.md) • [Module 13-104-06: Intersite Connectivity](../Reference%20Notes/13-104-06_administer_intersite_connectivity.md)

### B. Storage, Compute & Platform Services
* **[[Azure Storage Architecture and Data Governance|💾 Azure Storage Architecture and Data Governance]]**  
  *Role:* Storage Infrastructure • *Focus:* Blob access tiers (Hot/Cool/Cold/Archive), SAS vs RBAC, and LRS/ZRS/GRS redundancy.  
  *Reference:* [Module 13-104-08: Administer Azure Storage](../Reference%20Notes/13-104-08_administer_azure_storage.md)
* **[[Azure Virtual Machines and Compute Infrastructure|🖥️ Azure Virtual Machines and Compute Infrastructure]]**  
  *Role:* Compute Infrastructure • *Focus:* Hyper-V SKUs, Managed Disks, Host Caching rules, Availability Zones (99.99%), and Spot VMs.  
  *Reference:* [Module 13-104-09: Administer Azure Virtual Machines](../Reference%20Notes/13-104-09_administer_azure_virtual_machines.md)
* **[[Azure PaaS Compute, App Services, and Containers|🚀 Azure PaaS Compute, App Services, and Containers]]**  
  *Role:* Application Runtime • *Focus:* App Service Plans, Zero-Downtime Slot Swaps, ACI Container Groups, ACA, and AKS.  
  *Reference:* [Module 13-104-10: Administer PaaS Compute Options](../Reference%20Notes/13-104-10_administer_paas_compute_options.md)

### C. Business Continuity & Observability
* **[[Azure Data Protection, Backup, and Business Continuity|🛡️ Azure Data Protection, Backup, and Business Continuity]]**  
  *Role:* Disaster Recovery • *Focus:* Recovery Services Vault, Instant Restore, FLR iSCSI scripts, and Azure Site Recovery (ASR).  
  *Reference:* [Module 13-104-11: Administer Data Protection](../Reference%20Notes/13-104-11_administer_data_protection.md)
* **[[Azure Monitoring, Observability, and Log Analytics|📊 Azure Monitoring, Observability, and Log Analytics]]**  
  *Role:* Observability Plane • *Focus:* Metrics, Activity Logs, Azure Monitor Agent (AMA), DCRs, KQL queries, and Cost Budgets.  
  *Reference:* [Module 13-104-12: Administer Monitoring](../Reference%20Notes/13-104-12_administer_monitoring.md)

---

## 🐧 4. Linux OS & Kernel Internals

Low-level systems engineering anchoring container runtimes and cloud virtualization:

* **[[Linux Operating System Architecture and Kernel Mechanics|🐧 Linux Operating System Architecture and Kernel Mechanics]]**  
  *Role:* OS & Kernel Foundation • *Focus:* Kernel architecture, CFS process scheduler, VFS, systemd services, and file descriptors.  
  *References:* [Module 8-1: Linux Architecture & Kernel](../Reference%20Notes/8-1_linux_architecture_and_kernel.md) • [Module 8-2: Filesystems & Storage](../Reference%20Notes/8-2_filesystems_and_storage.md)

---

## 🔍 5. Dynamic Vault Explorer

Interactive Dataview tables continuously querying all landing notes and deeper-dive concepts:

### A. All Landing Notes by Domain
```dataview
TABLE role AS "Role", domains AS "Domains", reference_guides AS "Reference Guides"
FROM "Main Notes"
WHERE class = "landing-note"
SORT file.name ASC
```

### B. All Atomic Deeper Dive Notes
```dataview
TABLE parent_concept AS "Parent Concept", sub_type AS "Type", tags AS "Tags"
FROM "Main Notes"
WHERE class = "deeper-dive"
SORT parent_concept ASC, file.name ASC
```
