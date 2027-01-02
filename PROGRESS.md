# Lab progress tracker

**Current status**: 2 labs documented (untested); no documented executions or validated labs, scenarios or projects. Repository foundation changes do not count as lab execution. Update only after verifiable work.

| Work type | Planned target | Validated |
|---|---:|---:|
| Core and supplementary labs | 50 | 0 |
| Troubleshooting exercises | 12 | 0 |
| Integrated projects | 5 | 0 |

## Status definitions

- **Planned** — backlog item, no lab instructions or execution yet.
- **Documented** — instructions/architecture written, not run; code may be untested.
- **In progress** — execution started; record partial results and blockers.
- **Executed** — attempted in an authorized lab with recorded results, but full validation or cleanup check pending.
- **Validated** — acceptance checks passed, sanitized evidence exists, cleanup/cost review completed and the learner confirmed the outcome.
- **Blocked** — reason recorded (permissions, licensing, budget, quota, technical fault); no validation credit.

Evidence means a dated, redacted result, relevant command output or screenshot; examples and expected outputs do not count. A lab is only counted once. For partial objectives record remaining work rather than claiming full completion. When validated, link the actual evidence/implementation and record confirmation date; no invented timestamps or evidence.

## Lab records

See the [roadmap](ROADMAP.md) for scope and intended checks, and the [lab template](templates/lab-template.md) for implementation.

### [Identity and governance](01-identity-governance/README.md) — 0/6 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L01-01 | Entra users, groups and lifecycle | Documented (untested) | [Instructions](01-identity-governance/L01-01-entra-id/README.md); no execution evidence |
| L01-02 | RBAC scopes and access investigation | Documented (untested) | [Instructions](01-identity-governance/L01-02-rbac/README.md); no execution evidence |
| L01-03 | Resource groups, tags and locks | Planned | — |
| L01-04 | Policy and compliance | Planned | — |
| L01-05 | Management groups and subscriptions | Planned | — |
| L01-06 | Budgets and cost governance | Planned | — |

### [Networking](02-networking/README.md) — 0/8 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L02-01 | Virtual networks, subnets and IP addressing | Planned | — |
| L02-02 | NSGs, ASGs and effective rules | Planned | — |
| L02-03 | Peering and routing | Planned | — |
| L02-04 | Azure Bastion and secure VM access | Planned | — |
| L02-05 | PaaS service endpoints | Planned | — |
| L02-06 | Private endpoints and private DNS | Planned | — |
| L02-07 | Azure DNS and name resolution | Planned | — |
| L02-08 | Load balancing and Network Watcher | Planned | — |

### [Compute](03-compute/README.md) — 0/9 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L03-01 | Windows and Linux VM provisioning | Planned | — |
| L03-02 | Managed disks, snapshots and host encryption | Planned | — |
| L03-03 | VM resize and resource relocation | Planned | — |
| L03-04 | Availability and VM Scale Sets | Planned | — |
| L03-05 | Azure Container Registry and Container Instances | Planned | — |
| L03-06 | Azure Container Apps | Planned | — |
| L03-07 | App Service deployment and scaling | Planned | — |
| L03-08 | App Service TLS, DNS, networking and backup | Planned | — |
| L03-09 | VM extensions, images and patching | Planned | — |

### [Storage](04-storage/README.md) — 0/7 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L04-01 | Storage accounts and resilience | Planned | — |
| L04-02 | Storage access and delegated authorization | Planned | — |
| L04-03 | Network-restricted storage | Planned | — |
| L04-04 | Blob containers and lifecycle | Planned | — |
| L04-05 | Replication and data protection | Planned | — |
| L04-06 | Azure Files and identity-based access | Planned | — |
| L04-07 | Storage Explorer and AzCopy | Planned | — |

### [Monitoring](05-monitoring/README.md) — 0/5 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L05-01 | Metrics and diagnostic settings | Planned | — |
| L05-02 | Azure Monitor Agent and collection rules | Planned | — |
| L05-03 | KQL incident investigation | Planned | — |
| L05-04 | Alerting and response | Planned | — |
| L05-05 | Insights and connectivity diagnostics | Planned | — |

### [Backup and recovery](06-backup-recovery/README.md) — 0/4 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L06-01 | Vaults and backup policy | Planned | — |
| L06-02 | VM and file recovery | Planned | — |
| L06-03 | Backup jobs, reporting and alerts | Planned | — |
| L06-04 | Site Recovery and test failover | Planned | — |

### [Azure Virtual Desktop](07-avd/README.md) — 0/5 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L07-01 | AVD architecture and host pools | Planned | — |
| L07-02 | Workspace and application group entitlement | Planned | — |
| L07-03 | FSLogix and Azure Files | Planned | — |
| L07-04 | Host maintenance and scaling | Planned | — |
| L07-05 | AVD monitoring and session faults | Planned | — |

### [Automation](08-automation/README.md) — 0/6 validated

| ID | Lab | Status | Actual result / evidence / date |
|---|---|---|---|
| L08-01 | Azure CLI resource administration | Planned | — |
| L08-02 | PowerShell inventory and operations | Planned | — |
| L08-03 | ARM and Bicep deployments | Planned | — |
| L08-04 | Terraform infrastructure deployment | Planned | — |
| L08-05 | Azure Automation and managed identity | Planned | — |
| L08-06 | Repository validation and repeatable deployment | Planned | — |

## Troubleshooting — 0/12 validated

| ID | Scenario | Status | Actual result / evidence / date |
|---|---|---|---|
| T01 | RDP/SSH unavailable | Planned | — |
| T02 | VM deployment failure | Planned | — |
| T03 | High CPU or memory | Planned | — |
| T04 | NSG denies expected traffic | Planned | — |
| T05 | Peering or routing failure | Planned | — |
| T06 | DNS resolution failure | Planned | — |
| T07 | Unhealthy load balancer backend | Planned | — |
| T08 | Storage access denied | Planned | — |
| T09 | RBAC authorization failure | Planned | — |
| T10 | Backup job failure | Planned | — |
| T11 | AVD session host unavailable | Planned | — |
| T12 | FSLogix profile load failure | Planned | — |

## Integrated projects — 0/5 validated

| ID | Project | Status | Actual result / evidence / date |
|---|---|---|---|
| P01 | Enterprise-style hub-and-spoke network | Planned | — |
| P02 | Highly available application infrastructure | Planned | — |
| P03 | AVD environment with FSLogix | Planned | — |
| P04 | Monitoring and disaster recovery | Planned | — |
| P05 | Automated Azure infrastructure | Planned | — |

## Change procedure

1. Record changes at the individual ID level and add actual evidence links when available.
2. Recalculate the module and portfolio totals for validated items only; update the root README baseline/status as appropriate.
3. Reflect any uncovered exam objectives or coverage changes in the [coverage matrix](AZ104-COVERAGE.md).
4. Review for secrets and sensitive infrastructure data before committing.
