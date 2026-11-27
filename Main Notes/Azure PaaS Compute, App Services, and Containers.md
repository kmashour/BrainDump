---
obsidianUIMode: preview
class: landing-note
tier: main-note
role: workload
domains:
  - "azure"
  - "compute"
  - "containers"
related_concepts:
  - "[[Azure Virtual Machines and Compute Infrastructure]]"
  - "[[Kubernetes Workload Security and Container Hardening]]"
against:
  - "[[AWS Elastic Beanstalk Architecture]]"
reference_guides:
  - "[[Reference Notes/13-104-10_administer_paas_compute_options.md]]"
  - "[[Reference Notes/13-3_azure_compute_services_and_workload_paradigms.md]]"
tags:
  - azure/compute
  - azure/app-service
  - azure/containers
  - azure/aks
  - status/completed
---

# Azure PaaS Compute, App Services, and Containers

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Azure > **Azure PaaS Compute, App Services, and Containers**

---

## 🎯 Purpose (Why it is used)
Managing underlying operating systems, hypervisors, and security patch schedules diverts engineering effort away from core application code. **Azure Platform-as-a-Service (PaaS) and Container Services** provide managed runtime execution environments that abstract physical and virtual server management. From single-click web application hosting in **Azure App Services** to serverless container execution via **Azure Container Instances (ACI)**, modern microservice scaling in **Azure Container Apps (ACA)**, and enterprise orchestration in **Azure Kubernetes Service (AKS)**, Azure PaaS accelerates delivery while enforcing cloud-native scalability.

---

## ⚙️ Functionality (What it is doing)
Azure PaaS compute operates across three architectural paradigms:
1. **App Service Plan Abstraction:** An App Service Plan represents the underlying compute reservation (CPU, memory, VM instances) hosting one or multiple Web Apps, API Apps, or Mobile Apps. Scaling the Plan scales all hosted apps simultaneously.
2. **Zero-Downtime Deployment Slots:** Provides isolated staging environments (`staging`, `dev`) running alongside production on the same plan. Performing a **Slot Swap** swaps VIP routing tables at the frontend load balancer layer with zero dropped connections after warming up target worker processes.
3. **Containerized Compute Spectrum:**
   - **Azure Container Instances (ACI):** Serverless, isolated container execution on demand within seconds without cluster provisioning.
   - **Azure Container Apps (ACA):** Managed microservice platform built on AKS, KEDA (Kubernetes Event-driven Autoscaling), and Envoy, offering scale-to-zero capabilities and Dapr microservice building blocks.
   - **Azure Kubernetes Service (AKS):** Full-fledged managed Kubernetes cluster with automated control plane management, choice of networking models (Kubenet, Azure CNI, Azure CNI Overlay, Cilium eBPF), and integrated Azure RBAC.

```
+─────────────────────────────────────────────────────────────────────────────+
|                     AZURE PAAS COMPUTE HIERARCHY                            |
|                                                                             |
|   +─────────────────────────────────────────────────────────────────────+   |
|   |                  APP SERVICE PLAN (Standard / Premium)              |   |
|   |         Underlying Dedicated VM Compute Pool (CPU / RAM)            |   |
|   +──────────────────┬──────────────────────────────────┬───────────────+   |
|                      │                                  │                   |
|                      ▼                                  ▼                   |
|           +──────────────────────+          +──────────────────────+        |
|           | WebApp: Production   | <──────> | WebApp: Staging Slot |        |
|           | Port 443 Live Route  |   Swap   | Warm-Up & Validation |        |
|           +──────────────────────+          +──────────────────────+        |
|                                                                             |
|   +─────────────────────────────────────────────────────────────────────+   |
|   |                     CONTAINER COMPUTE PLANE                         |   |
|   |  - ACI: Serverless Bursting & One-Off Batch Containers              |   |
|   |  - ACA: Microservices with KEDA Scale-to-Zero & Dapr Mesh           |   |
|   |  - AKS: Production Kubernetes with CNI Overlay & Cilium eBPF        |   |
|   +─────────────────────────────────────────────────────────────────────+   |
+─────────────────────────────────────────────────────────────────────────────+
```

---

## 🏛️ Architectural Context (How it fits in the architecture)
* **Networking Plane:** Integrates into virtual networks via **Regional VNet Integration** (granting outbound access to private subnets) and **Private Endpoints** (securing inbound HTTP/S requests from internal networks).
* **Identity Plane:** Employs **User-Assigned and System-Assigned Managed Identities** to query Key Vault, Azure SQL, and Blob Storage without hardcoding database passwords or API keys in configuration files.
* **Storage Plane:** Binds to Azure Files over SMB 3.0 via App Service path mounts (`/mounts/data`), providing persistent storage for stateless container workloads.

---

## 🧩 Problem Solver (What problem it solves)
* **Eliminates OS Administration Overhead:** Automates security patching, framework runtime updates (Node.js, .NET, Python, Java), and web server configuration.
* **Prevents Deployment Outages:** Deployment slot swaps ensure that new application builds are completely loaded into RAM and verified by health probes before receiving production user traffic.
* **Solves Kubernetes IP Exhaustion:** The **Azure CNI Overlay** networking model assigns private RFC 1918 IPs exclusively to nodes while pods run on a private internal overlay CIDR, preventing large AKS clusters from consuming entire enterprise corporate VNet CIDR blocks.

---

## 🟢 Operational Impact (What will happen with it operating)
* Development teams push container images or Git repositories directly to production with integrated CI/CD pipelines.
* Applications scale automatically between 1 and 100 instances during unpredictable traffic surges using metric-based auto-scale rules (CPU%, Memory%, HTTP Queue Length).
* Microservices run cost-effectively by scaling down to exactly 0 instances when idle, completely eliminating compute billing during non-business hours.

---

## 🔴 Failure Impact (What will happen without it)
* **Plan Over-Density Thrashing:** Hosting too many active web applications on a single modest App Service Plan causes CPU contention, running all hosted apps out of memory and triggering cascading HTTP 503 Service Unavailable errors.
* **Sticky Setting Misconfigurations:** Forgetting to mark database connection strings as a "Deployment Slot Setting" causes the staging database to be mistakenly swapped into production during a deployment swap.
* **Unplanned Cold Starts:** Swapping deployment slots without configuring an `applicationInitialization` warm-up path causes user requests to experience extreme latency spikes while JIT compilers and database connection pools initialize.

---

## 🔍 Deeper Dive Notes
This table automatically displays all deeper notes, use cases, and pitfalls associated with **Azure PaaS Compute, App Services, and Containers**.

```dataview
TABLE sub_type AS "Type", tags AS "Tags", source_type AS "Source"
WHERE class = "deeper-dive" AND icontains(string(parent_concept), this.file.name)
SORT file.name ASC
```
