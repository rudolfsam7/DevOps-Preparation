# Azure Interview Questions & Answers (Easy → Medium → Hard)

A study guide for Azure DevOps / Cloud / Infrastructure interviews.
Every answer is written in simple language, with a short "say this in the interview" style.

## Table of Contents

1. [Azure Architecture](#1-azure-architecture)
2. [Virtual Network (VNet)](#2-virtual-network-vnet)
3. [Subnet](#3-subnet)
4. [Private Endpoint](#4-private-endpoint)
5. [Service Endpoint](#5-service-endpoint)
6. [Service Connection (Azure DevOps)](#6-service-connection-azure-devops)
7. [IAM (Entra ID + RBAC)](#7-iam-entra-id--rbac)
8. [PIM (Privileged Identity Management)](#8-pim-privileged-identity-management)
9. [Managed Disks](#9-managed-disks)
10. [Monitoring](#10-monitoring)
11. [Application Gateway](#11-application-gateway)
12. [Key Vault](#12-key-vault)
13. [Storage Account](#13-storage-account)
14. [Load Balancer](#14-load-balancer)
15. [Backup and Restore](#15-backup-and-restore)
16. [App Service](#16-app-service)
17. [Virtual Machines](#17-virtual-machines)
18. [AKS (Azure Kubernetes Service)](#18-aks-azure-kubernetes-service)
19. [Bonus: Scenario Questions](#19-bonus-scenario-questions)
20. [Bonus: Quick Cheat Sheet](#20-bonus-quick-cheat-sheet)

> Tip: Always answer in 3 steps: **Definition → How it works → Real example from your project.**

---

# 1. Azure Architecture

## 🟢 Easy

### Q1. What is the difference between IaaS, PaaS and SaaS?
| Model | You manage | Azure manages | Example |
|---|---|---|---|
| IaaS | OS, runtime, app, data | Hardware, network, virtualization | Virtual Machine |
| PaaS | App and data | OS, runtime, hardware | App Service, Azure SQL |
| SaaS | Only use it | Everything | Microsoft 365 |

**Easy way to remember:** IaaS = rent an empty flat. PaaS = rent a furnished flat. SaaS = stay in a hotel.

### Q2. What is a Region, Availability Zone and Region Pair?
- **Region**: A geographic area with one or more datacenters (e.g., Central India).
- **Availability Zone (AZ)**: Physically separate datacenters *inside* a region (each has its own power, cooling, network). Protects from a datacenter failure.
- **Region Pair**: Two regions in the same geography (e.g., Central India ↔ South India) used for disaster recovery and sequential platform updates.

### Q3. Explain the Azure resource hierarchy.
```
Tenant (Entra ID)
 └── Management Groups
      └── Subscriptions
           └── Resource Groups
                └── Resources (VM, VNet, Storage...)
```
- Policies and RBAC applied at a higher level are **inherited** by everything below.
- A resource group is a logical container; every resource belongs to exactly one RG.

### Q4. What is Azure Resource Manager (ARM)?
ARM is the management layer of Azure. Every request (portal, CLI, PowerShell, Terraform, Bicep) goes through ARM, which handles authentication, authorization and deployment. ARM templates / Bicep are declarative Infrastructure as Code (IaC) that ARM understands.

## 🟡 Medium

### Q5. Availability Set vs Availability Zone vs Region Pair – what is the difference?
| Feature | Protects from | VM SLA (approx.) |
|---|---|---|
| Availability Set | Rack/hardware failure inside one datacenter (Fault + Update Domains) | 99.95% |
| Availability Zone | Whole datacenter failure | 99.99% |
| Region Pair / multi-region | Whole region failure (disaster) | Depends on design |

### Q6. What is the Azure Well-Architected Framework? Name the pillars.
Five pillars: **Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency.**
Interview tip: pick one pillar and give an example. E.g., *Cost Optimization* → right-size VMs, use Reserved Instances, auto-shutdown dev VMs.

### Q7. What is a Hub-and-Spoke architecture?
- **Hub VNet**: Shared services — Azure Firewall, VPN/ExpressRoute gateway, Bastion, DNS.
- **Spoke VNets**: One per workload/app/environment, peered to the hub.
- Traffic from spokes to internet/on-prem goes through the hub firewall.
- **Why:** Central security, less cost (shared services), isolation between workloads.

### Q8. What is Azure Policy and how is it different from RBAC?
- **RBAC** = *Who* can do *what* (identity based).
- **Azure Policy** = *What* is allowed on resources (rules like "only allow Central India region", "VMs must have tags").
- Policy effects: `Deny`, `Audit`, `Append`, `Modify`, `DeployIfNotExists`.

## 🔴 Hard

### Q9. Design a highly available web application in Azure that survives a full region failure.
**Answer outline:**
1. **Global entry**: Azure Front Door (or Traffic Manager) routes users to the healthy region.
2. **Each region**: App Gateway/App Service (zone redundant) → App tier → DB.
3. **Database**: Azure SQL Failover Group or Cosmos DB multi-region writes.
4. **Storage**: GZRS / RA-GZRS.
5. **Secrets**: Key Vault in each region.
6. **Monitoring**: Central Log Analytics + alerts.
7. **Test**: Run DR drills; define **RTO** (how fast we recover) and **RPO** (how much data we can lose).

### Q10. How do you design an Azure Landing Zone / governance for 50 subscriptions?
- Management group structure: `Root → Platform (Identity, Connectivity, Management) + Landing Zones (Corp, Online) + Sandbox + Decommissioned`.
- Apply **Azure Policy** at management group level (allowed regions, mandatory tags, deny public IPs).
- Hub-and-spoke or Virtual WAN for networking.
- Central logging (one Log Analytics workspace), Defender for Cloud.
- Everything as code (Terraform/Bicep) with CI/CD (GitHub Actions / Azure DevOps).
- Note: *Azure Blueprints is deprecated* → use Template Specs, Deployment Stacks, Policy and IaC pipelines.

### Q11. Explain RTO and RPO. How do you choose a DR strategy?
- **RPO** = maximum acceptable data loss (time). **RTO** = maximum acceptable downtime.
- Strategies (cheap → expensive): **Backup & Restore → Pilot Light → Warm Standby → Active-Active.**
- Lower RTO/RPO = higher cost. Business decides the numbers; architect picks the strategy.

---

# 2. Virtual Network (VNet)

## 🟢 Easy

### Q1. What is a VNet?
A VNet is your **private network in Azure**. Resources (VMs, AKS, App Gateway…) inside it can talk to each other securely. You choose the IP address space (e.g., `10.0.0.0/16`), then divide it into subnets.

### Q2. Is a VNet global or regional?
**Regional.** It lives in one region and one subscription. To connect VNets across regions use **Global VNet Peering** or VPN.

### Q3. Do VNets have a cost?
VNet itself is **free**. You pay for things like peering data transfer, VPN/ExpressRoute gateways, NAT Gateway, Azure Firewall, public IPs.

### Q4. Can two VNets have the same / overlapping IP range?
They can exist, but they **cannot be peered or connected via VPN** if ranges overlap. Always plan IP ranges (IPAM) before building.

## 🟡 Medium

### Q5. VNet Peering vs VPN Gateway (VNet-to-VNet)?
| | VNet Peering | VPN Gateway |
|---|---|---|
| Path | Microsoft backbone, private | Encrypted tunnel over backbone/internet |
| Speed/latency | Low latency, high bandwidth | Limited by gateway SKU |
| Cost | Pay per GB transferred | Gateway hourly cost + data |
| Setup | Simple | Complex |

### Q6. Is VNet peering transitive?
**No.** If A↔B and B↔C, then A cannot reach C. Solutions: peer A↔C directly, or route via a hub **Azure Firewall/NVA** with User Defined Routes (UDR), or use Virtual WAN.

### Q7. NSG vs Azure Firewall?
| | NSG | Azure Firewall |
|---|---|---|
| Layer | L3/L4 (IP, port, protocol) | L3–L7 (FQDN, URL filtering, threat intel) |
| Applied to | Subnet or NIC | Central in hub VNet |
| Cost | Free | Paid |
| Stateful | Yes | Yes |
Use **both**: NSG for micro-segmentation, Firewall for central control.

### Q8. What is a UDR (User Defined Route)?
A custom route table that overrides Azure's default routing. Example: `0.0.0.0/0 → Next hop: Virtual Appliance (Firewall IP)` forces all internet traffic through the firewall.

## 🔴 Hard

### Q9. Explain how DNS works in a VNet and how you resolve names across VNets / on-prem.
- Default: Azure-provided DNS (`168.63.129.16`) resolves VM names within the same VNet only.
- Across VNets / private endpoints: use **Azure Private DNS Zones** linked to VNets.
- Hybrid (on-prem ↔ Azure): use **Azure DNS Private Resolver** (inbound endpoint for on-prem → Azure, outbound endpoint + forwarding rules for Azure → on-prem).
- Custom DNS server option: set the VNet DNS to your DC/BIND IP and forward unknown queries to `168.63.129.16`.

### Q10. Design hub-and-spoke where spoke-to-spoke traffic is inspected by a firewall.
1. Peer each spoke to hub. Enable **"Allow forwarded traffic"** on both sides.
2. Deploy Azure Firewall in hub (`AzureFirewallSubnet`).
3. Create a route table on each spoke subnet: `0.0.0.0/0` (and other spoke ranges) → Firewall private IP.
4. Add firewall network rules to allow only the needed traffic.
5. If using VPN gateway in hub: enable **"Use remote gateway"** on spoke, **"Allow gateway transit"** on hub.

### Q11. Two companies merged and both use `10.0.0.0/16`. How do you connect them?
- Best: re-IP one side (long term).
- Quick: put a **NAT** (Azure VPN Gateway NAT / Azure Firewall / NVA) between them to translate ranges.
- Or expose only specific services using **Private Link** (no IP overlap issue).

### Q12. VM in a VNet cannot reach the internet. How do you troubleshoot?
1. Check **NSG outbound rules** (effective security rules on NIC).
2. Check **Effective routes** – is a UDR sending traffic to a firewall that blocks it?
3. Is there a public IP / NAT Gateway / Firewall for outbound? (Default outbound access is being retired for new VNets – use NAT Gateway.)
4. DNS resolution OK? (`nslookup`)
5. Use **Network Watcher**: IP Flow Verify, Next Hop, Connection Troubleshoot.

---

# 3. Subnet

## 🟢 Easy

### Q1. What is a subnet?
A smaller range of IPs carved from the VNet address space (e.g., VNet `10.0.0.0/16` → subnet `10.0.1.0/24`). Used to group resources and apply NSGs/route tables.

### Q2. How many IPs does Azure reserve in each subnet?
**5 IPs**: network address (.0), default gateway (.1), two for Azure DNS (.2, .3), and broadcast (last IP).
Example: `/24` = 256 IPs − 5 = **251 usable**.

### Q3. What is the smallest and largest subnet size?
Smallest **/29** (8 IPs, 3 usable). Largest **/2** (VNet can be big, but practically use /16–/24).

### Q4. Can a subnet span multiple regions or VNets?
No. A subnet belongs to **one VNet** in **one region**.

## 🟡 Medium

### Q5. Name the special (reserved-name) subnets.
| Subnet name | Used for | Size guidance |
|---|---|---|
| `GatewaySubnet` | VPN / ExpressRoute gateway | /27 or larger |
| `AzureFirewallSubnet` | Azure Firewall | /26 |
| `AzureBastionSubnet` | Azure Bastion | /26 or larger |
| `AzureFirewallManagementSubnet` | Firewall forced tunneling | /26 |
| App Gateway subnet (any name, dedicated) | Application Gateway v2 | /24 recommended |

### Q6. NSG on subnet vs NSG on NIC – what happens when both exist?
Both are evaluated. **Inbound**: subnet NSG first, then NIC NSG. **Outbound**: NIC NSG first, then subnet NSG. Traffic must be allowed by both.

### Q7. What is subnet delegation?
Giving a subnet to a specific Azure PaaS service (e.g., `Microsoft.Web/serverFarms` for App Service VNet Integration, SQL Managed Instance, Container Instances) so that the service can create its own resources and rules inside it.

### Q8. How are NSG rules processed?
By **priority number (100–4096), lowest first**. First match wins and processing stops. Default rules (65000+) allow VNet-to-VNet and outbound internet, deny everything else inbound.

## 🔴 Hard

### Q9. How do you plan subnet sizes for AKS?
- **Azure CNI (classic)**: every **pod gets a VNet IP** → need many IPs. Formula: `(nodes + 1) × (max pods per node + 1)`. Example: 10 nodes × 30 pods ≈ 330+ IPs → /23 or bigger.
- **Azure CNI Overlay**: pods get IPs from a private overlay range; only nodes consume VNet IPs → much smaller subnet.
- Always keep room for **upgrade surge nodes** and scaling.

### Q10. Can you resize a subnet that already has resources?
Resizing is restricted when resources are attached. Best practice is to **plan with growth room** (don't use /28 for something that will scale). If needed: create a new bigger subnet, move/redeploy resources, delete the old one. Also, you can often **add an additional address prefix** to a subnet/VNet instead of replacing it.

### Q11. Traffic between two VMs in the same subnet is blocked. What do you check?
1. NSG rule on **NIC and subnet** (intra-subnet traffic is *allowed* by the default `AllowVnetInBound`, unless someone added a deny with higher priority).
2. **OS firewall** (Windows Firewall / iptables / firewalld).
3. **Application Security Groups** rules.
4. Effective routes (rare for same subnet).
5. Use **Network Watcher → IP Flow Verify**.

---

# 4. Private Endpoint

## 🟢 Easy

### Q1. What is a Private Endpoint?
A **network interface with a private IP** from your VNet that connects you privately to an Azure PaaS service (Storage, SQL, Key Vault, App Service, etc.) using **Azure Private Link**. Traffic never goes over the public internet.

### Q2. Why use a Private Endpoint?
- Remove public exposure of PaaS services.
- Meet compliance (data must not traverse internet).
- Allow on-prem access to PaaS over VPN/ExpressRoute.
- Protect against data exfiltration.

### Q3. Is Private Endpoint free?
No. You pay an hourly charge per endpoint + data processed.

### Q4. What is Private Link vs Private Endpoint?
- **Private Link** = the technology/service.
- **Private Endpoint** = the actual NIC you create in your VNet to use Private Link.

## 🟡 Medium

### Q5. Private Endpoint vs Service Endpoint?
| | Private Endpoint | Service Endpoint |
|---|---|---|
| IP used | Private IP in your VNet | Service keeps its **public IP** |
| Access from on-prem | **Yes** (VPN/ExpressRoute) | **No** |
| Granularity | A **specific resource** (one storage account) | The **whole service type** in a region (all Storage in region) |
| Data exfiltration protection | Strong | Weaker (needs Service Endpoint Policies) |
| Cost | Paid | Free |
| DNS change needed | **Yes** | No |

### Q6. Why is DNS the most important part of Private Endpoint?
The service name (e.g., `mystorage.blob.core.windows.net`) must resolve to the **private IP**. Azure does this using a **Private DNS Zone** such as `privatelink.blob.core.windows.net`. The public DNS name has a CNAME to `mystorage.privatelink.blob.core.windows.net` which is answered by the private zone **only if the zone is linked to your VNet**.

### Q7. Common Private DNS zone names?
| Service | Zone |
|---|---|
| Blob | `privatelink.blob.core.windows.net` |
| File | `privatelink.file.core.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Azure SQL | `privatelink.database.windows.net` |
| ACR | `privatelink.azurecr.io` |
| App Service | `privatelink.azurewebsites.net` |

### Q8. What are the connection approval states?
`Approved`, `Pending`, `Rejected`, `Disconnected`. If the resource is in another subscription/tenant, the owner must **approve** the connection.

## 🔴 Hard

### Q9. On-prem users cannot resolve the private endpoint – they get the public IP. Fix?
1. On-prem DNS must **forward** the `privatelink` zone (or the public zone name like `blob.core.windows.net`) to Azure.
2. Deploy **Azure DNS Private Resolver** with an **inbound endpoint** in the hub VNet.
3. Create **conditional forwarder** on on-prem DNS → inbound endpoint IP.
4. Ensure the Private DNS zone is linked to the hub VNet.
5. Test with `nslookup mystorage.blob.core.windows.net` from on-prem – must return `10.x.x.x`.
> Never forward directly to `168.63.129.16` from on-prem; it is only reachable from inside Azure.

### Q10. Private endpoint created but connection times out. Troubleshoot.
1. DNS returning private IP? (`nslookup`)
2. NSG on the PE subnet / client subnet – **Private endpoint network policies** (NSG/UDR support) must be enabled to apply NSG to PE.
3. Routing – client can reach PE subnet? (peering, UDR, firewall rules)
4. Target service firewall: set "Public network access" = Disabled and confirm connection is **Approved**.
5. Right **sub-resource** (`blob`, `file`, `vault`, `sqlServer`…).

### Q11. How would you completely lock down a storage account for an app in AKS?
- Disable public network access.
- Create Private Endpoint (`blob`) in the AKS VNet or a peered VNet.
- Private DNS zone linked to AKS VNet.
- Disable Shared Key access, use **Managed Identity / Workload Identity + RBAC**.
- Enable diagnostic logs to Log Analytics.

### Q12. One Private Endpoint, multiple VNets – is that possible?
Yes. Create the PE once in a hub VNet, peer the spokes, and link the **Private DNS zone to all VNets** that need access. No need for a PE per spoke.

---

# 5. Service Endpoint

## 🟢 Easy

### Q1. What is a Service Endpoint?
It lets a **subnet** reach an Azure PaaS service (Storage, SQL, Key Vault…) over the **Azure backbone**, and lets the service **allow only that subnet** in its firewall. Service still uses a public IP, but traffic is optimized and restricted.

### Q2. How do you enable it?
1. On the **subnet**: enable the service endpoint (e.g., `Microsoft.Storage`).
2. On the **PaaS resource firewall**: add the VNet/subnet as allowed.

### Q3. Does it cost money?
No, it's **free**.

### Q4. Does it need DNS changes?
No. The same public FQDN is used.

## 🟡 Medium

### Q5. What changes in the traffic when a Service Endpoint is on?
The source IP seen by the service changes from the VM's **public IP** to the VM's **private VNet identity**. So you cannot use the old public-IP firewall rule for these VMs; you must add a VNet rule.

### Q6. Limitations of Service Endpoints?
- **Not accessible from on-prem** (only from the VNet/subnet).
- Works with the **whole service in a region** (can't scope to one account without policies).
- Only supported services.
- Doesn't work across tenants easily.

### Q7. When would you still choose a Service Endpoint over a Private Endpoint?
When you need a quick, free, simple solution for Azure-only workloads, don't need on-prem access, and the extra cost/DNS work of Private Endpoint is not justified (e.g., dev/test).

### Q8. Can you use both together?
Yes, but PE takes preference for DNS-resolved traffic. Commonly you migrate from SE → PE gradually.

## 🔴 Hard

### Q9. What are Service Endpoint Policies?
They let you restrict a service endpoint to **specific resources** (e.g., only storage accounts X and Y) instead of *all* storage accounts. This reduces **data exfiltration** risk (user can't copy data to their personal storage account).

### Q10. Service endpoint enabled, VNet rule added, still `403`. Why?
1. The VM is in a different **region pair** or the service endpoint isn't enabled on the correct subnet.
2. Request goes through **Azure Firewall/NVA** (UDR) so the source isn't the subnet anymore.
3. The client is on-prem or behind NAT.
4. Storage account network rules default action is `Deny` and the endpoint propagation is not finished (takes a few minutes).
5. Authorization problem (RBAC / SAS) rather than network – 403 can be an auth issue, not a network issue.

### Q11. Service Endpoint vs Private Endpoint for compliance (PCI / banking)?
Choose **Private Endpoint**: it gives a private IP, resource-level isolation, on-prem reachability and the ability to fully disable the public endpoint.

---

# 6. Service Connection (Azure DevOps)

## 🟢 Easy

### Q1. What is a Service Connection?
A secure link between **Azure DevOps pipelines** and an external service (Azure subscription, GitHub, Docker registry, Kubernetes, SonarQube…). It stores the authentication details so the pipeline can deploy without hardcoding credentials.

### Q2. What types are commonly used?
- Azure Resource Manager (ARM) – deploy to Azure
- Docker Registry / ACR
- Kubernetes
- GitHub
- Generic / SSH / NuGet / npm

### Q3. How does a pipeline use it?
```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: 'my-service-connection'   # name of the service connection
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: az group list -o table
```

### Q4. Where do you create it?
Project Settings → Pipelines → **Service connections** → New.

## 🟡 Medium

### Q5. What are the authentication methods for an ARM service connection?
| Method | Description | Recommendation |
|---|---|---|
| **Workload Identity Federation (OIDC)** | No secret, token exchanged at runtime | ✅ Best / recommended |
| Service Principal with secret/certificate | Secret expires, must rotate | OK, but rotate regularly |
| Managed Identity | For self-hosted agents on Azure VMs | ✅ Good for private agents |

### Q6. What is the scope level of an ARM service connection?
- **Subscription** scope
- **Resource Group** scope (least privilege – preferred)
- **Management Group** scope
- Automatic vs manual creation (auto creates an SPN with Contributor; manual lets you reuse an existing SPN).

### Q7. What permissions does the service principal need?
Only what the pipeline needs. Example: `Contributor` on a single RG for deployments, `AcrPush` on ACR, `Key Vault Secrets User` for reading secrets. Avoid giving `Owner` or subscription-wide Contributor.

### Q8. Pipeline fails: "service connection could not be found / not authorized". Fix?
Open the service connection → **Security** → grant **access permission to the pipeline** (or turn on "Grant access to all pipelines" for non-prod). For YAML pipelines the first run asks for **Permit**.

## 🔴 Hard

### Q9. How do you secure service connections in an enterprise?
1. Use **Workload Identity Federation** (no secrets to leak).
2. **Least privilege** RBAC at RG level.
3. Add **Approvals and Checks** (manual approval, branch control, required template, business hours) on the connection/environment.
4. Restrict to specific pipelines, not "all pipelines".
5. Use **separate connections per environment** (dev/test/prod).
6. Limit who can edit/use the connection (Administrators / User roles).
7. Audit via Azure DevOps Audit logs and Entra sign-in logs of the SPN.

### Q10. Secret-based service connection stopped working suddenly. Why?
The **client secret expired** (default 6–24 months). Fix: create a new secret in Entra ID app registration → update the service connection → or better, convert to **Workload Identity Federation** so it never expires.

### Q11. Your pipeline must deploy to a private AKS / private storage. How?
Microsoft-hosted agents can't reach private endpoints. Use:
- **Self-hosted agents** (VM / VMSS / container in AKS) inside the VNet
- Or **Managed DevOps Pools** with VNet injection
- Agent uses a **Managed Identity** → service connection of type Managed Identity.

### Q12. Explain how OIDC federation removes secrets.
Azure DevOps issues a short-lived signed token for the pipeline run. Entra ID trusts it through a **federated credential** (issuer + subject like `sc://org/project/connection`). Entra exchanges it for an access token. No password is stored anywhere, so nothing can leak or expire.

---

# 7. IAM (Entra ID + RBAC)

## 🟢 Easy

### Q1. Authentication vs Authorization?
- **Authentication (AuthN)** = *Who are you?* (login, MFA)
- **Authorization (AuthZ)** = *What can you do?* (RBAC roles)

### Q2. What is Azure RBAC?
Role-Based Access Control: assign a **role** to a **security principal** at a **scope**.
`Role assignment = Who (user/group/SPN/MI) + What (role) + Where (scope)`

### Q3. Name the 4 fundamental built-in roles.
| Role | Can do |
|---|---|
| Owner | Everything + assign roles |
| Contributor | Everything except assign roles |
| Reader | View only |
| User Access Administrator | Manage access only |

### Q4. What are the scopes in RBAC?
Management Group → Subscription → Resource Group → Resource. Permissions are **inherited downward**.

## 🟡 Medium

### Q5. Entra ID roles vs Azure RBAC roles?
| | Entra ID roles | Azure RBAC roles |
|---|---|---|
| Controls | Directory (users, groups, apps, tenant settings) | Azure resources (VM, storage…) |
| Examples | Global Administrator, User Administrator | Owner, Contributor, Reader |
| Scope | Tenant / administrative unit | Mgmt group → resource |

### Q6. Service Principal vs Managed Identity?
- **Service Principal**: identity of an app registration; you manage secret/certificate.
- **Managed Identity**: identity managed by Azure, **no credentials to manage**.
  - *System-assigned*: tied to one resource, deleted with it.
  - *User-assigned*: separate resource, reusable across many resources.

### Q7. What's the best practice for assigning roles?
Assign to **groups**, not individual users; give **least privilege**; use the narrowest scope; use **PIM** for privileged access.

### Q8. What is a Conditional Access policy?
An Entra ID "if-then" rule: *If* user is from untrusted location / risky sign-in / unmanaged device, *then* require MFA / block / require compliant device.

## 🔴 Hard

### Q9. User has Contributor on the RG but still gets `403` when creating a role assignment. Why?
Contributor **cannot** write role assignments (`Microsoft.Authorization/*/write` is excluded). Need **Owner** or **User Access Administrator** (or a custom role with that action). Also check for a **Deny assignment** or **Azure Policy**/lock blocking it.

### Q10. What are custom roles? Give an example.
When built-in roles are too broad/narrow, create JSON with `Actions`, `NotActions`, `DataActions`, `AssignableScopes`.
Example: "VM Operator" – only start/stop/restart:
```json
{
  "Name": "VM Operator",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "AssignableScopes": ["/subscriptions/<sub-id>/resourceGroups/rg-app"]
}
```

### Q11. Control plane vs data plane permissions?
- **Control plane**: manage the resource (create storage account) – `Actions`.
- **Data plane**: access the data inside (read a blob) – `DataActions`.
Example: **Contributor** can create a storage account but cannot read blobs via RBAC; needs **Storage Blob Data Reader**.

### Q12. What is ABAC (conditions) in RBAC?
Attribute-Based Access Control adds **conditions** to role assignments, e.g., "Storage Blob Data Reader only to blobs with tag `Project=Alpha`". Gives finer control without making hundreds of roles.

### Q13. How do you troubleshoot "user can't access resource"?
1. Access control (IAM) → **Check access** for the user.
2. Check role at each scope + **inheritance**.
3. Look for **Deny assignments**, **locks**, **Policy**.
4. Check **Conditional Access / MFA** sign-in logs.
5. For data plane: is the user using the correct data role and network path (firewall / PE)?
6. Wait up to a few minutes for role propagation; refresh token (re-login).

---

# 8. PIM (Privileged Identity Management)

## 🟢 Easy

### Q1. What is PIM?
A Microsoft Entra feature that gives **just-in-time, time-limited** privileged access. Admins don't have permanent power; they **activate** a role only when needed.

### Q2. What problem does it solve?
Standing (permanent) admin access is a big security risk. PIM reduces the attack surface with temporary access, approvals, MFA and audit.

### Q3. Eligible vs Active assignment?
| | Meaning |
|---|---|
| **Eligible** | User *can* activate the role when needed (no access until activated) |
| **Active** | User has the role right now (permanent or time-bound) |

### Q4. Which license is needed?
Microsoft Entra **ID P2** (or Entra ID Governance).

## 🟡 Medium

### Q5. What can you configure for role activation?
- Maximum activation duration (e.g., 4 hours)
- Require **MFA**
- Require **justification** / ticket number
- Require **approval** from approvers
- Notifications by email
- Require Conditional Access authentication context

### Q6. What can PIM manage?
- **Microsoft Entra roles** (Global Admin…)
- **Azure resource roles** (Owner, Contributor… on subscriptions/RGs)
- **PIM for Groups** (group membership/ownership eligible)

### Q7. What are Access Reviews?
Periodic checks (e.g., every 90 days) where managers/owners confirm who still needs access. Unapproved access is **automatically removed**.

### Q8. How do you activate a role?
Portal → Entra ID / Azure → **PIM → My roles → Eligible assignments → Activate** → give reason + duration → (approval) → done. Role is removed automatically on expiry.

## 🔴 Hard

### Q9. Design privileged access for a team of 20 DevOps engineers in prod.
1. Put engineers in an Entra **group**; make the group **eligible** for `Contributor` on the prod RG using **PIM for Groups**.
2. Activation: max 4h, MFA + justification + ticket, approval required for `Owner`.
3. Use **access reviews** quarterly.
4. Create 2 **break-glass accounts** (cloud-only, excluded from Conditional Access, monitored with alerts).
5. Send PIM alerts and audit logs to Log Analytics / Sentinel.
6. Remove all permanent Owners.

### Q10. What is a break-glass (emergency access) account?
Highly privileged cloud-only accounts with long random passwords/FIDO keys, **excluded from Conditional Access and PIM**, used only when normal admin access fails (e.g., MFA outage). Any sign-in triggers an immediate alert.

### Q11. User activated role in PIM but still can't do the action. Why?
Role propagation delay (a few minutes) / token still has old claims (sign out and in) / activated at wrong scope / Deny assignment, Policy or Lock / the action is a data-plane action and needs a data role.

### Q12. Can PIM manage non-human identities (service principals)?
Eligible assignments are for users/groups. For service principals use **managed identities, least privilege, Workload Identity Federation, and Access Reviews**, not PIM activation.

---

# 9. Managed Disks

## 🟢 Easy

### Q1. What disk types does Azure offer?
| Type | Use case | Performance |
|---|---|---|
| Standard HDD | Backup, dev/test, rarely accessed | Low |
| Standard SSD | Web servers, light apps | Medium |
| Premium SSD | Production, databases | High |
| Premium SSD v2 | Tunable IOPS/throughput separately from size | Very high |
| Ultra Disk | Mission-critical DBs (SAP HANA, SQL) | Highest, sub-ms latency |

### Q2. What is a Managed Disk?
Azure manages the storage account and replication for you. You only choose type and size. (Unmanaged disks in your own storage account are legacy.)

### Q3. OS disk vs Data disk vs Temp disk?
- **OS disk**: has the operating system.
- **Data disk**: your app data; attach/detach, can be moved.
- **Temp disk**: local SSD on the host, **data is lost** on redeploy/resize/maintenance. Never store important data there (`D:` on Windows, `/mnt` on Linux).

### Q4. How can you increase disk size?
Increase size in portal/CLI (usually deallocate VM for older cases, now many disks support online expansion), then **extend the partition and filesystem inside the OS**. Disks can only be **expanded, not shrunk**.

## 🟡 Medium

### Q5. Types of disk encryption?
| Option | What it does |
|---|---|
| **SSE with platform-managed keys** | Default, at rest, Microsoft manages key |
| **SSE with customer-managed keys (CMK)** | Your key in Key Vault via Disk Encryption Set |
| **Azure Disk Encryption (ADE)** | BitLocker/DM-Crypt inside OS |
| **Encryption at host** | Encrypts temp disk + cache data end to end on VM host |
| **Confidential disk encryption** | For confidential VMs |

### Q6. Snapshot vs Azure Backup?
- **Snapshot**: point-in-time copy of one disk. Manual, no scheduling/retention management.
- **Azure Backup**: policy-based, scheduled, retention, app-consistent, vault-based, restore options.
Snapshots are good before a risky change; backups for regular protection.

### Q7. What is host caching and when to use which setting?
`None` (write-heavy, log disks), `ReadOnly` (read-heavy DB data files), `ReadWrite` (OS disk default). Never use ReadWrite for database data without care – risk of data loss.

### Q8. What is disk bursting?
Short-term ability to exceed baseline IOPS/throughput (credit-based or on-demand) to handle spikes — good for boot storms and unpredictable workloads.

## 🔴 Hard

### Q9. VM disk performance is low even with Premium SSD. Why?
Performance is limited by **both** the disk **and** the VM size (VM has max IOPS/throughput caps). Check: VM size limits, disk tier/size (IOPS depends on size for Premium SSD), caching mode, disk queue depth, striping multiple disks (RAID 0 / LVM), and consider Premium SSD v2 / Ultra.

### Q10. Premium SSD v2 vs Premium SSD vs Ultra?
- Premium SSD: IOPS tied to fixed size tiers (P10, P20…).
- **Premium SSD v2**: size, IOPS and MB/s are set **independently** → cost-efficient; no host caching; supported in selected regions/zones.
- **Ultra**: highest IOPS, sub-millisecond latency, adjustable on the fly; costs most.

### Q11. How do you move a VM disk to another Availability Zone / region?
1. Take a **snapshot** of the disk.
2. Create a new managed disk from the snapshot **in the target zone/region** (copy snapshot cross-region if needed).
3. Create a new VM and attach the disk (or use Azure Site Recovery / Azure Resource Mover).

### Q12. What is ZRS for managed disks?
Zone-Redundant Storage disks replicate synchronously across 3 zones — a disk survives a zone failure. Helpful for shared disks and clustered workloads (e.g., failover cluster).

### Q13. What are Shared Disks?
A managed disk attached to **multiple VMs** at the same time (for clusters like Windows Failover Cluster, SQL FCI, SAP ASCS). Requires cluster software to manage SCSI persistent reservations.

---

# 10. Monitoring

## 🟢 Easy

### Q1. What is Azure Monitor?
The central platform to **collect, analyze and act** on telemetry (metrics, logs, traces) from Azure, on-prem and other clouds.

### Q2. Metrics vs Logs?
| | Metrics | Logs |
|---|---|---|
| Data | Numbers over time (CPU %) | Text/events (errors, audit) |
| Latency | Near real-time | Minutes |
| Storage | Time-series DB | Log Analytics workspace |
| Query | Metrics Explorer | **KQL** |

### Q3. What is Log Analytics workspace?
A storage + query service for log data. You query using **KQL (Kusto Query Language)**.

### Q4. What is Application Insights?
APM (Application Performance Monitoring) for your app: requests, dependencies, exceptions, response times, distributed tracing, availability tests.

## 🟡 Medium

### Q5. What are Diagnostic Settings?
Configuration on a resource that sends its **platform logs and metrics** to: Log Analytics, Storage Account (archive), Event Hub (stream to SIEM), or partner solution.

### Q6. Explain Alerts and Action Groups.
- **Alert rule** = condition (metric/log query/activity log) + threshold + evaluation frequency.
- **Action group** = what happens: email, SMS, push, webhook, Logic App, Azure Function, ITSM ticket, Runbook.
- **Alert processing rules** = suppress alerts during maintenance windows.

### Q7. How do you monitor VMs today?
Install **Azure Monitor Agent (AMA)** + **Data Collection Rules (DCR)**; enable **VM Insights**. The old Log Analytics agent (MMA) is retired.

### Q8. Write a simple KQL query: VMs with CPU > 80% in last hour.
```kusto
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer
| where AvgCPU > 80
| order by AvgCPU desc
```

### Q9. Activity Log vs Resource (Diagnostic) Logs?
- **Activity log**: control-plane events (who created/deleted/changed a resource). Subscription level, 90 days retention.
- **Resource logs**: data-plane events inside a resource (e.g., storage read requests, Key Vault access). Must be enabled via Diagnostic Settings.

## 🔴 Hard

### Q10. Design centralized monitoring for 30 subscriptions.
1. One (or few regional) **Log Analytics workspace** in a management subscription.
2. **Azure Policy** (`DeployIfNotExists`) to auto-enable diagnostic settings and AMA/DCR on all resources.
3. Use RBAC (resource-context or table-level) so teams see only their data.
4. Alerts as code (Terraform/Bicep), consistent naming and severity.
5. Dashboards in **Azure Workbooks / Managed Grafana**.
6. Long-term retention to Storage (archive tier), stream security logs to **Microsoft Sentinel**.

### Q11. How do you control Log Analytics cost?
- Collect only needed tables/events using **DCR transformations / filters**.
- **Commitment tiers** (capacity reservation) when ingestion is high.
- Use **Basic Logs / Auxiliary logs** for cheap, rarely queried data.
- Set a **daily cap** carefully (can lose data).
- Reduce retention; archive to storage.
- Sample in Application Insights.

### Q12. How do you monitor AKS?
- **Container Insights** (logs + metrics to Log Analytics).
- **Azure Managed Prometheus + Managed Grafana** for metrics and dashboards.
- Alerts: node CPU/memory, pod restarts, `OOMKilled`, pending pods, disk pressure.
- Control plane logs (`kube-apiserver`, `audit`) via diagnostic settings.

### Q13. Application is slow. How do you find the root cause using Azure tools?
1. **Application Insights → Application Map / Performance**: find slow dependency (SQL, API).
2. **Failures** blade: exceptions.
3. **Live Metrics** for real-time view.
4. **VM/AKS metrics**: CPU, memory, disk queue.
5. **Network Watcher / Connection Monitor**: latency between tiers.
6. **KQL** to correlate by `operation_Id`.

---

# 11. Application Gateway

## 🟢 Easy

### Q1. What is Azure Application Gateway?
A **Layer 7 (HTTP/HTTPS) load balancer** with features like SSL termination, URL-based routing, cookie affinity and an optional **Web Application Firewall (WAF)**.

### Q2. Application Gateway vs Load Balancer?
| | Load Balancer | Application Gateway |
|---|---|---|
| OSI Layer | L4 (TCP/UDP) | L7 (HTTP/HTTPS) |
| Routing | IP + port | URL path, host header, headers |
| WAF | No | Yes |
| SSL offload | No | Yes |

### Q3. What is WAF?
Web Application Firewall protects against common attacks (SQL injection, XSS, OWASP Top 10, bots). Modes: **Detection** (log only) and **Prevention** (block).

### Q4. Which SKU should be used?
**v2** (Standard_v2 / WAF_v2): autoscaling, zone redundancy, static VIP, faster. v1 is retired/legacy.

## 🟡 Medium

### Q5. Explain the components of Application Gateway.
```
Client → Frontend IP → Listener → Routing Rule → Backend Settings (HTTP settings) → Backend Pool
                                              ↘ Health Probe
```
- **Frontend IP**: public/private IP.
- **Listener**: port + protocol + hostname (Basic or Multi-site).
- **Routing rule**: links listener to backend (Basic or Path-based).
- **Backend pool**: VMs, VMSS, App Service, IPs/FQDNs.
- **Backend settings**: protocol/port, cookie affinity, timeout, host name override.
- **Health probe**: checks backend health.

### Q6. SSL Termination vs End-to-End SSL?
- **SSL termination (offload)**: HTTPS ends at gateway; backend gets HTTP. Reduces backend CPU.
- **End-to-end SSL**: HTTPS client→gateway, gateway re-encrypts to backend HTTPS. Needed for compliance; backend cert must be trusted (root cert upload).

### Q7. Path-based vs Multi-site routing?
- **Path-based**: `/images/*` → pool A, `/api/*` → pool B (same hostname).
- **Multi-site**: `app1.contoso.com` → pool A, `app2.contoso.com` → pool B (hostname based).

### Q8. Subnet requirement?
A **dedicated subnet** (only App Gateway). Recommended **/24** for v2 for autoscale. NSG must allow `GatewayManager` ports 65200–65535 and the `AzureLoadBalancer` tag.

## 🔴 Hard

### Q9. Backend health shows "Unhealthy" / users get 502. Troubleshoot.
1. Health probe path/port/host correct? Does backend return **200–399**?
2. NSG/firewall on backend allows App Gateway subnet.
3. UDR on App GW subnet breaking traffic (v2 supports only `0.0.0.0/0 → Internet`).
4. Backend certificate not trusted (end-to-end SSL) or SNI/host header mismatch.
5. Timeout too low in backend settings.
6. DNS of backend FQDN not resolving from the gateway VNet.
7. Check **Backend Health** blade and **Access / Firewall logs**.

### Q10. App Gateway vs Front Door vs Traffic Manager vs Load Balancer?
| Service | Scope | Layer | Use |
|---|---|---|---|
| Load Balancer | Regional | L4 | Internal/external TCP/UDP |
| App Gateway | Regional | L7 | Web app routing, WAF in a region |
| Traffic Manager | Global | DNS | DNS-based failover/routing |
| Front Door | Global | L7 | Global HTTP routing, CDN, WAF, fast failover |
Typical global app: **Front Door → App Gateway (regional) → backend**.

### Q11. What is AGIC?
**Application Gateway Ingress Controller** – lets App Gateway act as an ingress for AKS by reading Kubernetes `Ingress` objects and configuring itself. Alternative: **Application Gateway for Containers** (newer) or NGINX ingress.

### Q12. How do you roll out WAF safely?
Start in **Detection mode** → review logs for false positives → add **exclusions / custom rules** → switch to **Prevention**. Use WAF policy per listener/site.

### Q13. How do you make an App Gateway private-only?
Use only a **private frontend IP**, or (with the private deployment feature) remove the public IP and use NSG/UDR rules accordingly. Place behind internal DNS; use a Private Link configuration if exposing to other VNets.

---

# 12. Key Vault

## 🟢 Easy

### Q1. What is Azure Key Vault?
A secure cloud service to store and control access to **secrets** (passwords, connection strings), **keys** (encryption keys) and **certificates**.

### Q2. Why not keep secrets in code or config files?
They leak through Git, logs and backups. Key Vault gives central control, auditing, rotation and RBAC.

### Q3. Standard vs Premium tier?
**Standard**: software-protected keys. **Premium**: HSM-backed keys. (Managed HSM = dedicated single-tenant HSM.)

### Q4. How does an app read a secret without a password?
Using **Managed Identity**. Give the identity `Key Vault Secrets User` role; the app gets a token from Entra ID and calls Key Vault.

## 🟡 Medium

### Q5. Access Policy vs RBAC for Key Vault?
| | Access Policy (old) | Azure RBAC (recommended) |
|---|---|---|
| Granularity | Vault level | Vault, or even individual secret level |
| Management | Per vault | Central, with PIM/Conditional Access |
| Roles | Permissions list | `Key Vault Secrets User/Officer`, `Crypto User`, `Administrator` |

### Q6. What are Soft Delete and Purge Protection?
- **Soft delete**: deleted vault/secret is kept 7–90 days and can be recovered.
- **Purge protection**: even admins cannot permanently delete before retention ends. Recommended for production.

### Q7. How does App Service use Key Vault secrets?
**Key Vault reference** in app settings:
`@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/DbPassword/)`
App Service identity must have access.

### Q8. How do you secure Key Vault network access?
Firewall (allowed IP/VNets) or **Private Endpoint** + disable public access. Enable **"Allow trusted Microsoft services"** if services like Backup/Disk Encryption need it.

## 🔴 Hard

### Q9. How do you rotate secrets automatically?
- Use **secret versions** – apps always request `latest` or reference without version.
- Set **expiry date** and Event Grid event `SecretNearExpiry` → Azure Function/Logic App generates new secret, updates the target system (DB password) and stores new version.
- For certificates: use built-in auto-renew with integrated CAs (DigiCert/GlobalSign) or ACME automation.
- For keys: **auto-rotation policy**.

### Q10. Customer-managed key (CMK) for Storage/Disks – how?
1. Create Key Vault (**soft delete + purge protection mandatory**) and a key.
2. Give the storage account's (or Disk Encryption Set's) **managed identity** `Key Vault Crypto Service Encryption User`.
3. Configure the resource to use the key. Rotating the key in Key Vault re-wraps the data key without re-encrypting all data.

### Q11. Key Vault throttling (HTTP 429) – what to do?
Cache secrets in the app (don't call on every request), use exponential back-off, load secrets at startup, split workloads across vaults, use Key Vault references / CSI driver caching.

### Q12. How does an AKS pod read Key Vault secrets?
**Secrets Store CSI Driver + Azure Key Vault provider**, authenticated using **Workload Identity**. Secrets are mounted as files (and optionally synced to Kubernetes Secrets). No secret stored in YAML.

### Q13. Key Vault DR – what if the region is down?
Key Vault data is **replicated to the paired region** (read-only during failover). For active-active designs keep **a vault per region** and sync secrets with automation. Always have soft-delete and backup/restore of individual secrets for portability.

---

# 13. Storage Account

## 🟢 Easy

### Q1. What services are in a Storage Account?
- **Blob** – unstructured data (images, backups, logs)
- **Files** – SMB/NFS file shares
- **Queue** – messaging
- **Table** – NoSQL key-value
- **Disks** – managed disk pages (internal)

### Q2. Explain redundancy options.
| Option | Copies | Protects from |
|---|---|---|
| LRS | 3 in one datacenter | Disk/rack failure |
| ZRS | 3 across zones | Datacenter (zone) failure |
| GRS | LRS + 3 in paired region | Region failure |
| GZRS | ZRS + copy in paired region | Zone + region failure |
| RA-GRS / RA-GZRS | Same as above + **read access** to secondary | Read from secondary any time |

### Q3. Access tiers?
**Hot** (frequent access, high storage cost, low access cost) → **Cool** (30 days min) → **Cold** (90 days) → **Archive** (180 days, offline; needs rehydration, takes hours).

### Q4. Blob types?
**Block blob** (files), **Append blob** (logs), **Page blob** (VHD/disks).

## 🟡 Medium

### Q5. Ways to authorize access to storage?
1. **Microsoft Entra ID + RBAC** (best)
2. **Shared Access Signature (SAS)** – time-limited, scoped token
3. **Account Key** (full access; avoid; can be disabled)
4. Anonymous public access (avoid; disable)

### Q6. Types of SAS?
- **User delegation SAS**: signed with Entra credentials (most secure).
- **Service SAS**: one service, signed with account key.
- **Account SAS**: multiple services, signed with account key.
Always use **HTTPS only**, minimum permissions, short expiry, stored access policy for revocation.

### Q7. What is Lifecycle Management?
Rules to automatically move blobs between tiers or delete them (e.g., after 30 days → Cool, 90 days → Archive, 365 days → Delete). Saves cost.

### Q8. Data protection features?
Soft delete (blobs/containers/shares), **versioning**, **point-in-time restore** (block blobs), **snapshots**, **change feed**, resource locks, **immutable storage (WORM)**.

## 🔴 Hard

### Q9. How do you secure a storage account end-to-end?
1. Disable public blob access and **disable Shared Key** (use Entra ID).
2. Network: **Private Endpoint** + disable public network access (or firewall + service endpoint).
3. Require **HTTPS** and **TLS 1.2+**.
4. CMK encryption (optional), infrastructure encryption (double).
5. Defender for Storage (malware scanning, threat detection).
6. Diagnostic logs → Log Analytics.
7. Soft delete + versioning + immutability for critical data.
8. Azure Policy to enforce all of the above.

### Q10. GRS vs GZRS vs RA-GRS – when to pick which? What about failover?
- Need zone + region resilience → **GZRS**. Need to read from secondary during an outage → **RA-** versions.
- **Customer-managed failover** promotes the secondary to primary (becomes LRS afterwards; some data loss possible depending on **Last Sync Time** – RPO is typically < 15 min, not guaranteed).

### Q11. What is ADLS Gen2?
Storage account with **Hierarchical Namespace (HNS)** enabled: real folders, POSIX-style ACLs, atomic rename; used for data lakes/analytics (Databricks, Synapse). Cannot be disabled after enabling (migration process required).

### Q12. Azure Files vs Blob – when to use which?
- **Azure Files**: lift-and-shift apps needing SMB/NFS shares, mounted as drive, AKS persistent volumes.
- **Blob**: object storage, web content, backups, big data, cheaper, accessed via REST/SDK.

### Q13. Object replication vs GRS?
- **GRS**: whole account replicated to the paired region only; Microsoft controls it.
- **Object replication**: **you choose** source/destination accounts, containers, filters, any region; async blob copy.

### Q14. How do you migrate large data to Azure Storage?
**AzCopy** (online, fast), **Azure Data Box** (offline, TBs–PBs), **Azure Storage Mover**, **Azure Data Factory**. Pick based on size × network bandwidth.

---

# 14. Load Balancer

## 🟢 Easy

### Q1. What is Azure Load Balancer?
A **Layer 4 (TCP/UDP)** load balancer that distributes traffic across healthy VMs/instances in a backend pool.

### Q2. Public vs Internal Load Balancer?
- **Public**: has a public IP; distributes internet traffic to backend VMs.
- **Internal (private)**: has a private IP; distributes traffic inside a VNet (e.g., web tier → app tier → DB tier).

### Q3. Basic vs Standard SKU?
**Standard** is the only one to use now (Basic was retired on 30 Sep 2025).
Standard: zone-redundant, up to 1000 instances, secure by default (needs NSG), SLA 99.99%, supports HA ports and outbound rules.

### Q4. What are the main components?
Frontend IP config, Backend pool, Health probes, Load-balancing rules, Inbound NAT rules, Outbound rules.

## 🟡 Medium

### Q5. How does Azure Load Balancer distribute traffic?
Default **5-tuple hash** (source IP, source port, dest IP, dest port, protocol). Same flow → same VM. Session persistence (source IP affinity) can use 2-tuple or 3-tuple.

### Q6. What are Health Probes?
Test backend health using TCP, HTTP or HTTPS. If a VM fails probes, new traffic isn't sent to it. Probe source is always **168.63.129.16** – must be allowed in NSG/OS firewall.

### Q7. Inbound NAT rule vs Load-balancing rule?
- **LB rule**: one frontend port → many backend VMs (load balanced).
- **NAT rule**: one frontend port → **one specific VM** (e.g., RDP/SSH per VM). Prefer **Bastion** over this.

### Q8. Load Balancer vs Application Gateway – when to use?
Use LB for non-HTTP (TCP/UDP, DB, custom protocols) or very high throughput/low latency. Use App Gateway for HTTP routing, SSL offload, WAF.

## 🔴 Hard

### Q9. What is SNAT port exhaustion and how do you fix it?
Outbound connections from VMs behind an LB share the LB public IP via **SNAT ports** (limited per IP, e.g., 64k split by pool size). Too many connections → failures/timeouts.
Fixes: use **NAT Gateway** (recommended), add more public IPs, use connection pooling/keep-alive, outbound rules with more ports allocated, Private Link for Azure services.

### Q10. Why does a VM in the backend pool of an internal LB fail to reach the LB frontend (hairpin)?
An internal LB **doesn't support** a backend VM connecting to its own frontend IP and being routed back to itself (same VM). Use a different VM, or restructure with an additional tier / App Gateway.

### Q11. What are HA Ports?
Standard internal LB rule with **protocol "All" and port 0** → load balances **all** TCP/UDP ports. Used for **Network Virtual Appliances (firewalls)** in an HA pair.

### Q12. What is Floating IP (Direct Server Return)?
Backend receives traffic with the **frontend IP** as the destination (not rewritten). Required for SQL Always On listener and NVAs where multiple frontends share the same backend port.

### Q13. What is Cross-region (Global) Load Balancer?
A Standard LB tier with a **global anycast public IP** that distributes traffic to regional load balancers across regions with low latency and instant failover (L4).

### Q14. Application was working then some VMs show probe failures. Steps?
1. Check app/service is listening on probe port.
2. Probe path returns 200 (HTTP probe).
3. NSG/OS firewall allows `AzureLoadBalancer` tag/168.63.129.16.
4. Check **LB metrics**: Health Probe Status, Data path availability.
5. Check CPU/memory overload on VM.

---

# 15. Backup and Restore

## 🟢 Easy

### Q1. What is Azure Backup?
A managed, secure, cost-effective service to back up VMs, SQL/SAP HANA in VMs, Azure Files, Blobs, Disks, AKS, PostgreSQL and on-prem machines.

### Q2. What is a Recovery Services Vault?
A storage container that holds backup data, backup policies and recovery points. (Newer workloads use **Backup Vault**.)

### Q3. What is a Backup Policy?
Defines **when** to back up (schedule) and **how long** to retain (daily/weekly/monthly/yearly).

### Q4. Does the VM need an agent for backup?
Azure VM backup uses the **VM extension** (installed automatically); no manual agent. On-prem needs MARS agent / MABS / DPM.

## 🟡 Medium

### Q5. How does Azure VM backup work?
1. Backup extension takes a **snapshot** (application-consistent via VSS on Windows; script-based / file-system consistent on Linux).
2. Snapshot is stored locally for fast **Instant Restore** (default 2 days, up to 5).
3. Data is transferred to the vault (incremental after the first full).

### Q6. What are the VM restore options?
- **Create new VM**
- **Restore disks** (then create VM yourself / use template)
- **Replace existing** (swap disks of the existing VM)
- **Cross-region restore** (to paired region secondary)
- **File recovery** (mount recovery point, copy individual files)

### Q7. What is Soft Delete for backup?
Deleted backup data is retained **14 additional days (default, free)** so you can recover from accidental/ransomware deletion. Can be extended / made "always-on".

### Q8. Backup redundancy options for vault?
LRS, ZRS, GRS (default), and cross-region restore with GRS. **Set it before first backup**; can't change once protected items exist (unless you stop protection and delete data).

## 🔴 Hard

### Q9. Azure Backup vs Azure Site Recovery (ASR)?
| | Azure Backup | Azure Site Recovery |
|---|---|---|
| Purpose | Data protection, long-term retention | **Disaster recovery** (failover) |
| RPO | Hours/day | Seconds–minutes (continuous replication) |
| RTO | Longer (restore) | Minutes (failover) |
| Retention | Days to years | Few days recovery points |
Use **both** for a complete strategy.

### Q10. How do you protect backups from ransomware / malicious admin?
- **Soft delete (always on)** + **immutable vault** (WORM) so recovery points can't be deleted.
- **Multi-User Authorization (MUA)** using **Resource Guard** in a different subscription/tenant.
- RBAC least privilege + PIM for backup admin roles.
- Enhanced security: encrypt with CMK, private endpoints for vault, alerts for critical operations.

### Q11. Restored VM boots but the application is not working. Why?
App-consistent vs crash-consistent backup: DB may need recovery. Also: new NIC/IP, DNS, NSG, domain trust, license, or missing managed identity/extension. Test restore regularly with a **runbook**.

### Q12. Design backup for 200 VMs with different criticality.
- Tag VMs (`backup=gold/silver/bronze`).
- Create 3 policies (e.g., Gold: daily + weekly/monthly/yearly 7 years; Silver: daily 30 days; Bronze: weekly).
- Use **Azure Policy** (`DeployIfNotExists`) to auto-enrol VMs by tag.
- GRS vault + cross-region restore for Gold.
- Backup Center for reports, alerts for failed jobs, monthly restore tests.

### Q13. How do you back up SQL Server running in an Azure VM?
Use **SQL in Azure VM backup** (workload-aware): full/differential/log backups, **15-minute RPO**, point-in-time restore, auto-protection for new databases. Needs a pre-registration script/permissions for `NT SERVICE\AzureWLBackupPluginSvc`.

---

# 16. App Service

## 🟢 Easy

### Q1. What is Azure App Service?
A fully managed **PaaS** to host web apps, REST APIs, mobile backends, and WebJobs (.NET, Java, Node, Python, PHP, containers) without managing servers.

### Q2. What is an App Service Plan?
The **compute (VM) that runs your apps**: region, OS, size, number of instances. Multiple apps can share a plan. **You pay for the plan**, not per app.

### Q3. App Service Plan tiers?
Free/Shared (dev), **Basic**, **Standard**, **Premium (v3)**, **Isolated (ASE v3)**. Features like **deployment slots**, autoscale and VNet integration depend on tier.

### Q4. Scale up vs Scale out?
- **Scale up (vertical)**: bigger VM size (more CPU/RAM).
- **Scale out (horizontal)**: more instances; supports **autoscale** rules (CPU > 70% → +1 instance).

## 🟡 Medium

### Q5. What are Deployment Slots?
Live copies of your app (e.g., `staging`) with their own hostname. Deploy to staging → test → **swap** into production with **zero downtime**. Requires Standard tier or above.

### Q6. What happens in a slot swap?
Target slot settings are applied to the source slot → the source is **warmed up** → routing rules are switched → previous production moves to the staging slot (**instant rollback** by swapping again). **Slot settings** (sticky) stay with the slot.

### Q7. VNet Integration vs Private Endpoint for App Service?
| | VNet Integration | Private Endpoint |
|---|---|---|
| Direction | **Outbound** from app → VNet resources (SQL PE, VMs) | **Inbound** to the app via private IP |
| Result | App can reach private resources | App is reachable only privately |
Often use **both** for a fully private app.

### Q8. How does an App Service access SQL / Key Vault without passwords?
Enable **System-assigned Managed Identity**, grant it a role/db user (`CREATE USER [appname] FROM EXTERNAL PROVIDER`), and connect using Entra authentication.

## 🔴 Hard

### Q9. App Service returns 503 / is slow. How do you troubleshoot?
1. **Diagnose and solve problems** blade (best first stop).
2. Check plan CPU/memory – scale up/out; check **noisy neighbor** apps on same plan.
3. **Always On** disabled (cold starts)?
4. App Insights → exceptions, slow dependencies.
5. Check **Log stream**, Kudu console (`https://<app>.scm.azurewebsites.net`).
6. SNAT port exhaustion for outbound calls (use connection pooling, NAT Gateway with VNet integration).
7. Recent deployment? Swap back.

### Q10. What is App Service Environment (ASE) v3?
A **single-tenant**, fully isolated deployment of App Service **inside your VNet** – for high scale, compliance, internal-only (ILB) apps. More expensive; no shared infrastructure.

### Q11. How to restrict access to an App Service?
- **Access Restrictions** (IP, VNet/service endpoint, Service Tags – e.g., only Front Door/App Gateway).
- **Private Endpoint** (disable public access).
- Authentication (Easy Auth with Entra ID).
- Verify `X-Azure-FDID` header when behind Front Door.

### Q12. Blue-green / canary on App Service?
Use **slots with traffic %** ("Testing in production") to send e.g. 10% traffic to staging; monitor; then swap. CI/CD pipeline stage: deploy to slot → smoke tests → swap.

### Q13. How do you back up and DR an App Service?
- Built-in **Backup** (app + config + linked DB) to storage.
- Infra as Code + CI/CD to redeploy in another region.
- Front Door/Traffic Manager across two App Services in paired regions.
- Slots are **not** a DR mechanism (same plan/region).

---

# 17. Virtual Machines

## 🟢 Easy

### Q1. What are VM size families?
| Series | Optimized for |
|---|---|
| B | Burstable, dev/test |
| D | General purpose |
| E | Memory optimized (DBs) |
| F | Compute optimized |
| L | Storage optimized |
| N | GPU |
| M | Very large memory (SAP HANA) |

### Q2. Pricing options?
Pay-as-you-go, **Reserved Instances** (1/3 year, up to ~70% savings), **Savings Plans**, **Spot VMs** (cheap, can be evicted), **Azure Hybrid Benefit** (use your Windows/SQL/RHEL/SUSE licenses).

### Q3. What happens when you Stop vs Deallocate a VM?
- **Stopped (from inside OS)**: still allocated, **still billed** for compute.
- **Stopped (deallocated)** via portal/CLI: compute billing stops (disks still billed), public IP (dynamic) may change.

### Q4. How do you connect to a VM securely?
**Azure Bastion** (browser-based RDP/SSH over TLS, no public IP), **JIT VM access** (Defender for Cloud), or VPN/ExpressRoute. Avoid open RDP/SSH to the internet.

## 🟡 Medium

### Q5. What is a VM Scale Set (VMSS)?
A group of identical, load-balanced VMs that **autoscale** by metrics or schedule. Use **Flexible orchestration** (recommended; mix VM types, zones, fault domain spreading).

### Q6. What are VM Extensions?
Small apps that run post-deployment: Custom Script, Azure Monitor Agent, Antimalware, Disk Encryption, DSC/Ansible, Backup. Used to configure VMs automatically.

### Q7. What is Cloud-init / Custom Data?
A way to run configuration scripts at first boot of a Linux VM (install packages, create users). Windows uses Custom Script Extension.

### Q8. How do you patch Azure VMs?
**Azure Update Manager** – schedule patching, assess compliance, maintenance configurations, automatic VM guest patching (platform-orchestrated).

### Q9. Fault Domain vs Update Domain?
- **Fault domain**: group sharing power/network (rack). Spread VMs to survive hardware failure.
- **Update domain**: group of VMs rebooted together during planned maintenance.

## 🔴 Hard

### Q10. Cannot RDP/SSH into a VM. Troubleshooting steps?
1. VM running? Check **boot diagnostics / serial console**.
2. **NSG** (NIC & subnet) allows 3389/22 from your IP. **IP Flow Verify**.
3. Effective routes/UDR, Azure Firewall rules, Bastion subnet.
4. OS firewall, RDP/SSH service running, disk full or high CPU.
5. **Reset password / Reset configuration** via VM Access extension (`Run Command`).
6. Redeploy VM to a new host if platform problem.

### Q11. How to design a highly available 3-tier app on VMs?
- Web tier: VMSS/VMs in **Availability Zones** behind **App Gateway**.
- App tier: VMs in zones behind **Internal LB**.
- DB tier: SQL Always On / PostgreSQL replicas across zones.
- Separate subnets + NSGs, Bastion, Key Vault, Backup, Monitor, Update Manager.
- DR to paired region with **Site Recovery**.

### Q12. What is Trusted Launch?
Security for Gen2 VMs: **Secure Boot, vTPM, Boot integrity monitoring** → protects against rootkits and bootkits. Default recommended for new VMs.

### Q13. VM resize fails with "allocation failed". Why and fix?
The cluster hosting the VM doesn't have capacity for the new size. Fix: **deallocate VM** then resize (allows moving to another cluster), try a different size/series, different zone, or reserve capacity with **Capacity Reservations**.

### Q14. What is Accelerated Networking and Proximity Placement Group?
- **Accelerated Networking (SR-IOV)**: bypasses host virtual switch → lower latency, higher throughput, less CPU use.
- **Proximity Placement Group**: puts VMs physically close in one datacenter for ultra-low latency (trade-off: less resilience / capacity risk).

### Q15. How do you migrate on-prem VMs to Azure?
**Azure Migrate**: discover & assess (sizing, cost, readiness) → replicate (agentless for VMware/Hyper-V or agent-based) → test migration → cutover → decommission. Consider rehost / replatform / refactor strategy.

---

# 18. AKS (Azure Kubernetes Service)

## 🟢 Easy

### Q1. What is AKS?
Azure's managed Kubernetes. Azure manages the **control plane** (API server, etcd, scheduler) for free; you manage and pay for the **worker nodes** (VMs / node pools). The Standard tier adds a financially backed SLA.

### Q2. Basic Kubernetes objects to know?
| Object | Purpose |
|---|---|
| Pod | Smallest unit; one or more containers |
| Deployment | Manages replicas and rolling updates |
| Service | Stable IP/DNS for pods (ClusterIP, NodePort, LoadBalancer) |
| Ingress | HTTP routing into the cluster |
| ConfigMap / Secret | Config and sensitive data |
| PV / PVC | Persistent storage |
| Namespace | Logical isolation |

### Q3. System node pool vs User node pool?
- **System pool**: runs critical system pods (CoreDNS, metrics-server). At least 1 required (3 recommended in production).
- **User pool**: runs your application workloads; can scale to zero, different VM sizes/GPU.

### Q4. How does AKS pull images from ACR?
Attach ACR to AKS: `az aks update -n myAKS -g myRG --attach-acr myACR` (grants `AcrPull` to the kubelet identity). No image pull secrets needed.

## 🟡 Medium

### Q5. Networking models in AKS?
| Model | Pod IPs | Notes |
|---|---|---|
| **kubenet** | Pods use NAT behind node IP | Simple, small IP use; being retired – avoid for new clusters |
| **Azure CNI** | Pods get **VNet IPs** | Needs large subnet, direct pod connectivity |
| **Azure CNI Overlay** | Pods use overlay CIDR, nodes use VNet IPs | Scales well, saves IPs (**recommended**) |
| **Cilium (powered by eBPF)** | Advanced networking + network policies | Performance, observability |

### Q6. Scaling in AKS: HPA vs Cluster Autoscaler vs KEDA?
- **HPA**: scales **pods** by CPU/memory/custom metrics.
- **Cluster Autoscaler**: adds/removes **nodes** when pods are Pending (or nodes are underused).
- **KEDA**: event-driven pod scaling (queue length, Kafka lag, cron), scale to zero.
- **VPA**: adjusts pod requests/limits.

### Q7. Ways to expose an app?
`Service type=LoadBalancer` (L4, Azure LB), **Ingress controller** (NGINX / App Routing add-on), **Application Gateway for Containers/AGIC**, Internal LB annotation for private services.

### Q8. How is RBAC handled in AKS?
Use **Entra ID integration + Azure RBAC for Kubernetes authorization** (roles like *Azure Kubernetes Service RBAC Cluster Admin/Reader*), disable local accounts, and use **Kubernetes RBAC** (Role/ClusterRole bindings) for namespace-level control.

### Q9. How do you upgrade an AKS cluster?
`az aks upgrade` – control plane first, then node pools using **surge** nodes (rolling upgrade). Use **PodDisruptionBudgets**, multiple replicas, test in non-prod, set **maintenance windows**, and auto-upgrade channels (`patch`, `stable`, `rapid`, `node-image`).

## 🔴 Hard

### Q10. What is a Private AKS cluster?
The API server gets a **private IP** (via Private Link) – no public endpoint. You access it from the VNet/peered networks, VPN, a jump box, or `az aks command invoke`. CI/CD needs **self-hosted agents** inside the network.

### Q11. How do pods access Azure resources securely?
**Microsoft Entra Workload Identity**: Kubernetes ServiceAccount is federated with a user-assigned managed identity via OIDC issuer → pod gets token for Azure (Key Vault, Storage, SQL) with **no secrets**. (Replaces the deprecated *Pod Identity*.)

### Q12. Pod stuck in `Pending` / `CrashLoopBackOff` / `ImagePullBackOff` / `OOMKilled` – what do you do?
| Status | Likely cause | Commands/Fix |
|---|---|---|
| **Pending** | Not enough CPU/mem, node selector/taints, PVC not bound | `kubectl describe pod`, check events, scale nodes |
| **ImagePullBackOff** | Wrong image/tag, no ACR access, private network | Check name, `AcrPull`, DNS/PE to ACR |
| **CrashLoopBackOff** | App crashes, bad config/secret, failing probe | `kubectl logs --previous`, fix config/probes |
| **OOMKilled** | Memory limit too low / leak | Raise limits, profile app |
Always: `kubectl get events --sort-by=.lastTimestamp`.

### Q13. How do you secure an AKS cluster?
1. Private cluster, **authorized IP ranges**, Entra ID + Azure RBAC, disable local accounts.
2. **Network Policies** (Azure / Calico / Cilium) – default deny between namespaces.
3. **Azure Policy for AKS** (no privileged containers, allowed registries).
4. **Defender for Containers**, image scanning in ACR.
5. Secrets via **Key Vault CSI driver**.
6. Pod Security Standards / admission control.
7. Restrict egress with **Azure Firewall + UDR**.
8. Keep cluster and node images patched.

### Q14. How to make AKS highly available?
- **Standard/Premium tier** (uptime SLA) for the control plane.
- Spread node pools across **3 Availability Zones**.
- Multiple replicas + **PodDisruptionBudgets** + **topology spread constraints** / anti-affinity.
- Zone-redundant storage (ZRS disks) for stateful workloads.
- Multi-region AKS with **Front Door** and GitOps (Flux/Argo CD) for consistency.

### Q15. Persistent storage options?
- **Azure Disk (CSI)**: block, single pod (RWO), fast.
- **Azure Files (CSI)**: shared (RWX), SMB/NFS.
- **Azure Blob (CSI/BlobFuse)**: large unstructured data.
- Use `StorageClass`, enable **volume snapshots**, back up with **AKS Backup**/Velero.

### Q16. How does CI/CD to AKS look in your pipeline?
```
Code push → Build (Docker) → Scan (Trivy/Defender) → Push to ACR → 
Deploy with Helm/Kustomize/kubectl (or GitOps via Flux/Argo CD) → Smoke test → Promote
```
Auth with **OIDC / Workload Identity Federation** service connection (no stored secrets), environment approvals for prod.

---

# 19. Bonus: Scenario Questions

### S1. A web app in App Service must talk to Azure SQL privately and be reachable only from the company network. Design?
- App Service: **VNet Integration** (outbound) + **Private Endpoint** (inbound), public access disabled.
- Azure SQL: **Private Endpoint**, public access off, private DNS zone `privatelink.database.windows.net` linked to VNet.
- Auth with **Managed Identity** (no password).
- On-prem users connect via VPN/ExpressRoute; DNS via **DNS Private Resolver**.
- Logs to Log Analytics; WAF in front if internet-facing is needed (Front Door/App Gateway).

### S2. Deployment pipeline fails with `AuthorizationFailed` for Terraform.
Check the **service connection's** service principal role & scope, resource provider registration, Azure Policy denial, state storage account permissions (`Storage Blob Data Contributor`), and whether the SPN secret expired. Use `az role assignment list --assignee <appId>`.

### S3. Reduce Azure cost by 30% – what do you check?
Right-size VMs (Advisor), delete unattached disks / unused public IPs, auto-shutdown dev/test, **Reservations / Savings Plans**, Hybrid Benefit, storage lifecycle policies, Log Analytics ingestion filters, spot VMs for batch, scale-to-zero (KEDA/App Service autoscale), tag + budgets + Cost Management alerts.

### S4. Ransomware wiped a VM and its backup. How to prevent next time?
Immutable vault, soft delete (always-on), MUA with Resource Guard, PIM for backup admin, separate backup subscription, network isolation, Defender for Cloud alerts, regular restore drills.

### S5. Secure access for third-party vendor needing temporary access to one VM.
Create a **guest user** (B2B) in a group, give **eligible** role via **PIM** for limited time, access through **Bastion/JIT**, enforce MFA via Conditional Access, enable session logging, **access review** and auto-expire.

### S6. Users report intermittent failures behind Load Balancer – only some requests fail.
Check probe health per instance, one bad VM still marked healthy (probe too shallow), SNAT exhaustion, session persistence, NSG rules differing between VMs, app memory leak on a single node, then use LB metrics + app logs correlated by instance.

---

# 20. Bonus: Quick Cheat Sheet

| Topic | One-line memory trick |
|---|---|
| IaaS / PaaS / SaaS | Rent empty flat / furnished flat / hotel |
| AZ vs Region Pair | AZ = datacenter failure, Pair = region failure |
| VNet peering | Not transitive |
| Subnet reserved IPs | 5 (.0, .1, .2, .3, last) |
| Private Endpoint | Private IP, DNS zone needed, works from on-prem |
| Service Endpoint | Free, public IP stays, no on-prem |
| Service connection | Prefer Workload Identity Federation (no secret) |
| RBAC formula | Who + Role + Scope |
| Contributor | Can't assign roles |
| PIM | Eligible → Activate → Expires |
| Disk performance | Limited by disk **and** VM size |
| Temp disk | Data can be lost |
| Monitor | Metrics = numbers, Logs = KQL |
| App Gateway | L7 + WAF; LB = L4 |
| Key Vault | Use RBAC + Managed Identity + soft delete + purge protection |
| Storage redundancy | LRS < ZRS < GRS < GZRS |
| LB probe IP | 168.63.129.16 |
| Backup vs ASR | Backup = restore data, ASR = failover DR |
| App Service slots | Standard tier+, swap = zero downtime |
| VM stopped vs deallocated | Only deallocated stops compute billing |
| AKS | Control plane managed, nodes = you; Overlay CNI + Workload Identity |

---

### How to use this guide
1. Read **Easy** first – make sure you can explain in your own words.
2. Practice **Medium** with a real example from your project (e.g., Terraform, GitHub Actions, AKS deployments).
3. For **Hard**, practice drawing the architecture on paper and explain trade-offs.
4. Try the commands/KQL in a free Azure subscription so you can answer "have you done this?" confidently.

Good luck with your interviews! 🚀
