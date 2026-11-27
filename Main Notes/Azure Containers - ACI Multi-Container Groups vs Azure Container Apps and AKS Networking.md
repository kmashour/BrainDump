---
obsidianUIMode: preview
class: deeper-dive
tier: main-note
parent_concept: "[[Azure PaaS Compute, App Services, and Containers]]"
sub_type: architecture
source_type: documentation
source_url: "https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-groups"
author: "John Savill / Scott Duffy / Moe Intelligence"
course_title: "AZ-104 Azure Administrator Master Series"
tags:
  - azure/containers
  - azure/aci
  - azure/aca
  - azure/aks
---

# Azure Containers - ACI Multi-Container Groups vs Azure Container Apps and AKS Networking

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > [[Azure PaaS Compute, App Services, and Containers]] > **ACI Multi-Container Groups vs Azure Container Apps and AKS Networking**

---

## 📑 The Azure Container Compute Spectrum

Azure provides three distinct tiers for hosting OCI/Docker containerized workloads:

| Service | Primary Architecture | Scaling Capabilities | Virtual Network Integration | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Azure Container Instances (ACI)** | Serverless, standalone container or **Container Group** (similar to a Kubernetes Pod). | Manual scale; no built-in autoscaling or load balancing. | Dedicated delegated subnet (private RFC 1918 IP) or public IP. | One-off batch jobs, CI/CD build agents, temporary data processing scripts. |
| **Azure Container Apps (ACA)** | Fully managed serverless microservices platform built on top of AKS, Envoy proxy, and KEDA. | Automatic scaling from **0 to N instances** based on HTTP requests, queue messages, or custom events. | Native VNet integration (internal or external environments). | Microservice APIs, event-driven background workers, web apps needing scale-to-zero. |
| **Azure Kubernetes Service (AKS)** | Enterprise Kubernetes orchestrator managing dedicated Linux/Windows worker nodes. | Horizontal Pod Autoscaler (HPA) + Cluster Autoscaler / Karpenter. | Kubenet, Azure CNI, Azure CNI Overlay, Cilium eBPF. | Complex multi-tenant microservices, custom operators, high-scale enterprise architectures. |

---

### 1. Azure Container Instances (ACI) Container Groups
An **ACI Container Group** is the direct equivalent of a Kubernetes Pod:
* **Shared Lifecycle:** All containers within the group are scheduled on the same host machine, start together, share the same network namespace (localhost routing), and can share attached Azure File storage volumes.
* **Declarative Deployment:** While single ACI containers can be launched imperatively (`az container create`), multi-container groups **must be deployed using an ARM template or YAML specification**.

```yaml
# ACI Multi-Container Group: App + Logging Sidecar
apiVersion: 2021-10-01
location: eastus
name: webapp-with-sidecar
properties:
  containers:
  - name: web-service
    properties:
      image: nginx:alpine
      resources:
        requests:
          cpu: 1
          memoryInGB: 1.5
      ports:
      - port: 80
  - name: log-collector
    properties:
      image: fluent/fluent-bit:latest
      resources:
        requests:
          cpu: 0.5
          memoryInGB: 0.5
  osType: Linux
  ipAddress:
    type: Public
    ports:
    - protocol: tcp
      port: 80
```

---

### 2. AKS Networking Evolution: Kubenet vs Azure CNI vs Overlay
Choosing the wrong network plugin when provisioning an AKS cluster can lead to severe IP address exhaustion or operational re-architecting:

1. **Kubenet (Basic / Legacy):**
   - Nodes receive private VNet IPs. Pods receive private IP addresses from a private internal subnet (`10.244.0.0/16`) and traverse out via host NAT.
   - *Limitation:* Outbound NAT adds minor latency; pods cannot be directly reached by on-premises hosts without ingress controllers.
2. **Azure CNI (Direct IP Assignment):**
   - Every single Pod is assigned a real, routable IP address directly from the Azure Virtual Network subnet!
   - *Catastrophic Trap:* In a 50-node cluster running 30 pods per node, Azure CNI consumes **1,500 private IP addresses** from the corporate subnet! Enterprises quickly exhaust corporate RFC 1918 IP spaces.
3. **Azure CNI Overlay (Modern Enterprise Standard):**
   - Solves the IP exhaustion dilemma: only worker nodes consume corporate VNet IPs. Pods receive IPs from an independent internal overlay CIDR.
   - Delivers high performance without depleting corporate VNet address pools.

*Read more in [[Reference Notes/13-104-10_administer_paas_compute_options.md#2-azure-container-instances-aci--container-groups]]*
