---
obsidianUIMode: preview
class: pattern-note
tier: main-note
domains:
  - "azure"
  - "kubernetes"
  - "security"
components:
  - "[[Microsoft Entra ID and Cloud Workload Identity]]"
  - "[[Kubernetes Workload Security and Container Hardening]]"
  - "[[Kubernetes ServiceAccounts and Workload Identity]]"
sources:
  - "Azure Kubernetes Service (AKS) Workload Identity Documentation"
  - "Microsoft Entra Workload ID Federation"
tags:
  - architecture/pattern
  - azure/identity
  - kubernetes/security
  - cloud/oidc
---

# Pattern: Enterprise Azure Workload Identity Federation with Kubernetes ServiceAccounts

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Patterns > **Enterprise Azure Workload Identity Federation with Kubernetes ServiceAccounts**

---

## 🏛️ Architectural Context

In modern containerized environments, pods running on Kubernetes frequently need to interact with external cloud resources (e.g. Azure Key Vault, Azure Blob Storage, Azure Cosmos DB). 

Historically, engineers passed secrets into containers using static service principal credentials or relied on **aad-pod-identity** (which used NMI daemonsets to intercept Azure Instance Metadata Service `169.254.169.254` calls via iptables packet rewriting). This legacy approach introduced severe scaling bottlenecks and security vulnerabilities (e.g., node-wide identity leakage).

**Azure Workload Identity** replaces interceptors with native **OpenID Connect (OIDC) Federation**:
1. The AKS cluster exposes a public OIDC discovery document (`https://<region>.oic.prod-aks.azure.com/.../.well-known/openid-configuration`).
2. A Kubernetes ServiceAccount is bound directly to an Azure **User-Assigned Managed Identity (UAMI)**.
3. The Kubernetes API server signs an ephemeral, projected service account token containing the Pod's identity claims.
4. The pod exchanges this token directly with the Microsoft Entra ID token endpoint via HTTPS, receiving a short-lived Azure access token **without saving any static secrets, passwords, or client secrets in the cluster**.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Pod Process (SDK)
    participant K8s as K8s Projected Volume
    participant Entra as Microsoft Entra ID (OIDC Endpoint)
    participant Cloud as Azure Resource (Key Vault / Storage)

    Note over Dev,K8s: Kubelet projects signed JWT to /var/run/secrets/tokens/azure-identity-token
    Dev->>Entra: 1. Exchange K8s JWT for Azure Access Token (client_assertion)
    Entra->>Entra: 2. Validate JWT signature against AKS OIDC Issuer URL
    Entra-->>Dev: 3. Return short-lived Azure Access Token (OAuth2)
    Dev->>Cloud: 4. Query Cloud Resource with Bearer Token
    Cloud-->>Dev: 5. Return authorized data payload
```

---

## ⚖️ Trade-offs & Alternatives

### 1. Hardcoded Service Principals vs Workload Identity
* **Service Principals in Kubernetes Secrets:** High operational overhead (secret rotation every 1–2 years), risk of credential leakage in Git repositories or container dumps, difficult auditing.
* **Workload Identity (Zero Trust Standard):** 100% passwordless; tokens expire every 1 hour; identities are cryptographically anchored to specific namespaces and service account names.

### 2. AAD Pod Identity (Legacy) vs Azure Workload Identity (Modern)
* **AAD Pod Identity (Deprecated):** Modifies host iptables; intercepts IMDS; high node CPU overhead; does not support multi-cloud or non-Azure Kubernetes clusters.
* **Azure Workload Identity (OIDC Federation):** Pure application-level standard (RFC 7523); no host daemonsets; zero iptables tampering; works identically on AWS EKS or on-premises Kubernetes federating with Azure!

---

## 🛠️ Verification & Practical Implementation

### 1. Configure Microsoft Entra Federated Credential
```bash
# Bind the Kubernetes ServiceAccount to the Azure Managed Identity
az identity federated-credential create \
  --name "k8s-finance-pod-federation" \
  --identity-name "uami-finance-processor" \
  --resource-group "rg-enterprise-identity" \
  --issuer "https://eastus.oic.prod-aks.azure.com/b54e7.../ " \
  --subject "system:serviceaccount:payments:finance-sa" \
  --audience "api://AzureADTokenExchange"
```

### 2. Pod Specification with Projected Identity
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: finance-sa
  namespace: payments
  annotations:
    azure.workload.identity/client-id: "33333333-3333-3333-3333-333333333333"
---
apiVersion: v1
kind: Pod
metadata:
  name: payment-processor
  namespace: payments
  labels:
    azure.workload.identity/use: "true"
spec:
  serviceAccountName: finance-sa
  containers:
  - name: processor
    image: myorg/payment-engine:v2
    # Azure mutating webhook automatically injects:
    # - AZURE_CLIENT_ID
    # - AZURE_TENANT_ID
    # - AZURE_FEDERATED_TOKEN_FILE
    # - AZURE_AUTHORITY_HOST
```

*See related architectural foundations in [[Reference Notes/13-104-02_administer_identity.md#4-azure-ad-managed-identities--enterprise-service-principals]] and [[Main Notes/Microsoft Entra ID and Cloud Workload Identity.md]]*
