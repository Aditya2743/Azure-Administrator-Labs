# Azure Administrator learning roadmap

Goal: build an honest, reproducible, job-ready Azure administration portfolio with AZ-104 as the core and AVD/FSLogix as a supplementary specialization. This is a **backlog**, not a record of completed work. Start from [Progress](PROGRESS.md); check [exam coverage](AZ104-COVERAGE.md).

## Suggested sequence

A flexible 12-week plan at roughly two hours of study on study days. Some labs require tenant licensing, region/SKU support, quota, domains or billable services; arrange prerequisites or defer them rather than pretending to test. The plan may extend beyond 12 weeks. Design-only alternatives stay unvalidated until tested.

| Week | Focus | Planned work |
|---|---|---|
| 1 | Foundation, identity and governance | L01-01 through L01-06 |
| 2–3 | Networking | L02-01 through L02-08 |
| 4–5 | Compute, containers, App Service | L03-01 through L03-09 |
| 6 | Storage | L04-01 through L04-07 |
| 7 | Monitoring and KQL | L05-01 through L05-05 |
| 8 | Backup and recovery | L06-01 through L06-04 |
| 9 | CLI, PowerShell and ARM/Bicep | L08-01 through L08-03 |
| 10 | AVD and FSLogix | L07-01 through L07-05 |
| 11 | Terraform, automation and incident drills | L08-04 through L08-06; T01–T12, started alongside each module |
| 12 | Portfolio integration and review | P01–P05; retest priority gaps and extend the schedule if needed |

## Lab catalog

Every item below is **Planned**. Scope and checks are intended outcomes, not results. Lab IDs are stable; update the tracker as work progresses. The module README files are the existing landing pages.

### 01 — [Identity and governance](01-identity-governance/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L01-01 | Entra users, groups and lifecycle | Create test users and groups; update properties, license assignment, invite a guest, and review membership; test SSPR where licensed. |
| L01-02 | RBAC scopes and access investigation | Assign built-in roles at resource, resource-group and subscription scopes; compare inherited access; reproduce and resolve a denied operation. |
| L01-03 | Resource groups, tags and locks | Organize disposable resources and verify tag and lock behavior; remove the lock safely before cleanup. |
| L01-04 | Policy and compliance | Assign a scoped policy, evaluate compliance and test remediation where supported. |
| L01-05 | Management groups and subscriptions | Explore management hierarchy, subscription context and policy/role inheritance using authorized sandbox scopes. |
| L01-06 | Budgets and cost governance | Configure a budget and alerts, inspect cost analysis and review Advisor recommendations; explain why an alert is not a spending cap. |

### 02 — [Networking](02-networking/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L02-01 | Virtual networks, subnets and IP addressing | Design CIDR, create VNets/subnets, inspect NIC private addressing and configure a public IP only if required. |
| L02-02 | NSGs, ASGs and effective rules | Associate security rules with lab subnets/NICs and ASGs; inspect effective rules and demonstrate allowed/blocked traffic. |
| L02-03 | Peering and routing | Peer nonoverlapping VNets; create a safe user-defined route and inspect effective routes and connectivity. |
| L02-04 | Azure Bastion and secure VM access | Plan or deploy an eligible Bastion configuration; demonstrate private administrative access without internet-exposed RDP/SSH. |
| L02-05 | PaaS service endpoints | Restrict a test storage service to an authorized subnet and validate access from permitted and denied sources. |
| L02-06 | Private endpoints and private DNS | Configure private connectivity and DNS resolution; compare with service endpoints. |
| L02-07 | Azure DNS and name resolution | Configure a DNS zone, records and resolution tests; document public versus private DNS. |
| L02-08 | Load balancing and Network Watcher | Configure a lab internal or public Standard Load Balancer; test health probes, inspect backend behavior and troubleshoot using connectivity tools. |

### 03 — [Compute](03-compute/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L03-01 | Windows and Linux VM provisioning | Deploy test VMs, inspect extensions, power states, sizes and secure access; deallocate after testing. |
| L03-02 | Managed disks, snapshots and host encryption | Attach/resize disks, snapshot and restore test data; configure encryption at host if supported. |
| L03-03 | VM resize and resource relocation | Resize a VM and practice supported resource-group/subscription moves; plan or test regional relocation with dependencies. |
| L03-04 | Availability and VM Scale Sets | Compare sets and zones; deploy a small VMSS, configure scaling and validate instance health. |
| L03-05 | Azure Container Registry and Container Instances | Create a registry, publish a benign test image and run it in ACI; adjust resources and inspect logs. |
| L03-06 | Azure Container Apps | Deploy a benign container app; configure replica limits and a scaling trigger; observe revisions and resource use. |
| L03-07 | App Service deployment and scaling | Create an App Service plan and sample app, configure scaling and a deployment slot where the tier supports it. |
| L03-08 | App Service TLS, DNS, networking and backup | Map a test DNS name where available, verify TLS settings, configure supported network and backup options; document tier requirements. |
| L03-09 | VM extensions, images and patching | Practice safe extension deployment, image versioning and Azure Update Manager assessment on disposable machines; document rollback. |

### 04 — [Storage](04-storage/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L04-01 | Storage accounts and resilience | Create a test account; evaluate supported redundancy choices and encryption settings; document service/region constraints. |
| L04-02 | Storage access and delegated authorization | Configure access keys, narrowly scoped expiring SAS and a stored access policy where supported; validate access and revoke test credentials. |
| L04-03 | Network-restricted storage | Apply firewall/VNet restrictions, validate permitted access and blocked access; cross-reference endpoint labs. |
| L04-04 | Blob containers and lifecycle | Create a container, set appropriate tiers and lifecycle transitions; inspect test blob versions and soft-delete recovery including container recovery. |
| L04-05 | Replication and data protection | Configure eligible object replication between test accounts; compare redundancy and replication; validate source/destination behavior. |
| L04-06 | Azure Files and identity-based access | Create an SMB share; configure a supported identity method and permissions in a suitable lab; test snapshots and share soft delete. |
| L04-07 | Storage Explorer and AzCopy | Copy non-sensitive sample files using scoped identity/access, verify results and diagnose common transfer errors. |

### 05 — [Monitoring](05-monitoring/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L05-01 | Metrics and diagnostic settings | Interpret metrics; route supported resource logs to a workspace and inspect ingestion. |
| L05-02 | Azure Monitor Agent and collection rules | Associate a DCR with a disposable VM; validate agent status and incoming events or performance data. |
| L05-03 | KQL incident investigation | Query, filter, aggregate and correlate sanitized lab records; distinguish actual output from example queries. |
| L05-04 | Alerting and response | Create metric/log alerts, an action group and an alert processing rule; validate notification and suppression behavior. |
| L05-05 | Insights and connectivity diagnostics | Inspect VM, storage and network monitoring; configure Connection Monitor and validate a connectivity failure and recovery. |

### 06 — [Backup and recovery](06-backup-recovery/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L06-01 | Vaults and backup policy | Compare Recovery Services and Backup vaults, create applicable lab vaults, set a supported retention policy and document costs. |
| L06-02 | VM and file recovery | Protect a disposable VM; restore test data or a VM to an isolated target; validate recovery and file recovery. |
| L06-03 | Backup jobs, reporting and alerts | Inspect job status, configure notifications/reporting where supported, and investigate a failed job safely. |
| L06-04 | Site Recovery and test failover | Plan or configure supported replication, test failover into an isolated network and clean up; document failover and recovery sequencing. |

### 07 — [Azure Virtual Desktop](07-avd/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L07-01 | AVD architecture and host pools | Design pooled versus personal access; configure a small host pool and register a test session host if prerequisites are available. |
| L07-02 | Workspace and application group entitlement | Publish desktop/RemoteApp as appropriate, assign an authorized test user and validate launch. |
| L07-03 | FSLogix and Azure Files | Design identity-based share access, profile container settings and capacity; test persistent profiles in an eligible sandbox. |
| L07-04 | Host maintenance and scaling | Practice drain mode, sessions, image maintenance and an AVD scaling plan; validate impact without affecting real users. |
| L07-05 | AVD monitoring and session faults | Use diagnostics to investigate registration, launch, performance and profile problems; document a reproducible safe scenario. |

### 08 — [Automation](08-automation/README.md)

| ID | Lab | Intended scope and validation |
|---|---|---|
| L08-01 | Azure CLI resource administration | Use explicit subscription context, list/tag lab resources and perform a scoped deployment with validation. |
| L08-02 | PowerShell inventory and operations | Use Az modules, select context, produce sanitized resource inventory and automate a repeatable lab operation. |
| L08-03 | ARM and Bicep deployments | Interpret and modify ARM JSON and Bicep; validate/what-if and deploy to a test group; export an ARM template and decompile to Bicep, checking results. |
| L08-04 | Terraform infrastructure deployment | Plan, apply and destroy an isolated resource group/VNet; protect state, provider credentials and variable files. |
| L08-05 | Azure Automation and managed identity | Design or configure a least-privilege sandbox runbook using managed identity; test a non-destructive inventory task. |
| L08-06 | Repository validation and repeatable deployment | Design documentation/link checks and template linting; use local or CI validation without deploying cloud resources automatically. |

## Troubleshooting practice (12 scenario targets)

These are controlled sandbox simulations or documented exercises; do not induce incidents in production. For every scenario, capture scope, baseline, commands/logs, cause, rollback and verified recovery using the [incident template](templates/incident-template.md).

| ID | Scenario |
|---|---|
| T01 | RDP/SSH unavailable |
| T02 | VM deployment failure |
| T03 | High CPU or memory |
| T04 | NSG denies expected traffic |
| T05 | Peering or routing failure |
| T06 | DNS resolution failure |
| T07 | Unhealthy load balancer backend |
| T08 | Storage access denied |
| T09 | RBAC authorization failure |
| T10 | Backup job failure |
| T11 | AVD session host unavailable |
| T12 | FSLogix profile load failure |

## Integrated portfolio projects (5 targets)

Use prior labs as building blocks. Design a small, testable environment first, estimate cost, get access and validate incrementally. Portfolio projects are not enterprise customer deployments.

| ID | Project | Intended scope |
|---|---|---|
| P01 | Enterprise-style hub-and-spoke network | Secure connectivity, peering, DNS, NSGs, routing and restricted administration. |
| P02 | Highly available application infrastructure | Two-zone or set-based compute where supported, load balancing, monitoring and backup. |
| P03 | AVD environment with FSLogix | Host pools, app group, workspace, identities, Azure Files profiles, session validation and scaling. |
| P04 | Monitoring and disaster recovery | Workspace, alerting, backup and a controlled recovery test with measured results. |
| P05 | Automated Azure infrastructure | Deploy a small lab using Bicep/ARM and compare Azure CLI, PowerShell and Terraform workflows; verify cleanup. |

## Review gates

- Before running a lab: document prerequisites, subscription scope, cost, rollback and expected outcome.
- After running: compare actual results to expected results and attach sanitized evidence.
- After cleanup: verify remaining resources and costs, note legitimate retained dependencies.
- For interview prep: explain design trade-offs, access flow and incident diagnosis without overstating personal experience.
- Before exam preparation review: re-check the [current Microsoft study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) and any changed objectives.
