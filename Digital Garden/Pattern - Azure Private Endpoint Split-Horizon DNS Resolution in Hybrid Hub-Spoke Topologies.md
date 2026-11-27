---
obsidianUIMode: preview
class: pattern-note
tier: main-note
domains:
  - "azure"
  - "networking"
  - "linux"
components:
  - "[[Azure Virtual Networking and Intersite Connectivity]]"
  - "[[Azure Storage Architecture and Data Governance]]"
sources:
  - "Azure Architecture Center: Private Link and DNS at scale"
tags:
  - architecture/pattern
  - azure/networking
  - azure/private-link
  - azure/dns
---

# Pattern: Azure Private Endpoint Split-Horizon DNS Resolution in Hybrid Hub-Spoke Topologies

**Breadcrumbs:** [[Main Notes/0-Index|🏠 Index]] > Patterns > **Azure Private Endpoint Split-Horizon DNS Resolution in Hybrid Hub-Spoke Topologies**

---

## 🏛️ Architectural Context

When enterprise workloads consume Azure PaaS services (such as Azure Storage Accounts, Key Vaults, or Azure SQL), security best practices mandate disabling public Internet access and provisioning an **Azure Private Endpoint**. A Private Endpoint injects a virtual network interface (vNIC) with a private RFC 1918 IP address into a designated workload subnet.

However, resolving the private IP address creates a critical architectural challenge known as the **Split-Horizon DNS Problem**:
1. The client must continue to query the canonical public FQDN (e.g. `storagecorp.blob.core.windows.net`) to preserve TLS SNI certificate validation.
2. The Azure public DNS system returns a `CNAME` pointing to the private link zone (e.g. `storagecorp.privatelink.blob.core.windows.net`).
3. If queried from the Internet, the CNAME resolves to the public virtual IP (VIP).
4. If queried from an authorized private VNet, the query must intercept the CNAME and resolve to the **Private IP (`10.0.4.15`)**.
5. Hybrid on-premises clients (and branch offices connected via ExpressRoute or VPN) cannot query the Azure Wire Server IP (`168.63.129.16`) directly from on-premises because that IP is a non-routable link-local anycast address.

```mermaid
flowchart TD
    subgraph OnPremDatacenter ["On-Premises Datacenter (Hybrid)"]
        direction TB
        OnPremClient["Linux / Windows Client"]
        OnPremDNS["Internal DNS Forwarder (BIND / WinDNS)"]
        OnPremClient -->|"Query: storagecorp.blob.core.windows.net"| OnPremDNS
    end

    subgraph AzureHubVNet ["Hub Virtual Network (10.0.0.0/16)"]
        direction TB
        Resolver["Azure DNS Private Resolver (Inbound Endpoint: 10.0.1.4)"]
        PrivateZone["Azure Private DNS Zone: privatelink.blob.core.windows.net\n(Record: storagecorp -> 10.2.0.5)"]
        WireServer["Azure Magic Wire Server (168.63.129.16)"]
        Resolver --> WireServer
        WireServer --> PrivateZone
    end

    subgraph AzureSpokeVNet ["Spoke Virtual Network (10.2.0.0/16)"]
        direction TB
        PrivateEndpoint["Private Endpoint vNIC (10.2.0.5)"]
        StorageBackend["Azure Storage Account Service"]
        PrivateEndpoint --> StorageBackend
    end

    OnPremDNS -->|"Conditional Forward (*.blob.core.windows.net)"| Resolver
    PrivateZone -.->|"Virtual Network Link"| AzureHubVNet
    PrivateZone -.->|"Virtual Network Link"| AzureSpokeVNet
```

---

## ⚖️ Trade-offs & Alternatives

### 1. Centralized Hub vs Decentralized Spoke DNS Zones
* **Decentralized Spoke Model (Anti-Pattern):** Linking a distinct Private DNS Zone to every spoke VNet creates duplicate records, leads to split brain state drift, and breaks cross-spoke communication.
* **Centralized Hub Architecture (Enterprise Standard):** A single central Private DNS Zone (`privatelink.blob.core.windows.net`) is provisioned in the Hub subscription and linked to the Hub VNet. All spokes and on-premises forwarders route queries through the central hub.

### 2. Azure DNS Private Resolver vs Custom DNS VMs
* **Custom IaaS DNS Forwarders (e.g. BIND on Linux / Windows DNS):**
  - *Pros:* Low direct software license cost.
  - *Cons:* High operational maintenance overhead (patching, high availability clustering, scale limits).
* **Azure DNS Private Resolver (Native PaaS):**
  - *Pros:* Fully managed, highly available across Availability Zones, handles millions of queries with zero patching.
  - *Cons:* Fixed monthly infrastructure cost per inbound/outbound endpoint.

---

## 🛠️ Verification & Practical Implementation

### 1. On-Premises BIND Conditional Forwarder Configuration (`named.conf`)
```text
zone "blob.core.windows.net" {
    type forward;
    forward only;
    forwarders {
        10.0.1.4; // Azure DNS Private Resolver Inbound Endpoint IP
    };
};
```

### 2. End-to-End Resolution Verification on Linux
```bash
# 1. Verify resolution against the Azure Private Resolver inbound endpoint
dig storagecorp.blob.core.windows.net @10.0.1.4

# Expected Output:
# storagecorp.blob.core.windows.net.      IN CNAME storagecorp.privatelink.blob.core.windows.net.
# storagecorp.privatelink.blob.core.windows.net. IN A 10.2.0.5

# 2. Verify TLS handshake succeeds with the private endpoint
curl -Iv https://storagecorp.blob.core.windows.net
# Verifies that TLS SNI negotiation succeeds without certificate mismatch errors!
```

*See related architectural foundations in [[Reference Notes/13-104-06_administer_intersite_connectivity.md#4-azure-private-link--private-endpoints]] and [[Reference Notes/13-104-05_administer_virtual_networking.md#3-azure-dns-architecture--private-dns-zones]]*
