# AZ-104 coverage matrix

Source: [Microsoft AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104), skills outline effective April 17, 2026 (checked during repository foundation review). Recheck this guide before the exam; Microsoft may revise objectives.

This matrix maps topic groups to **planned** lab IDs in the [roadmap](ROADMAP.md). All rows currently have status **Planned / not validated**. A mapped topic is not evidence of practical competence or exam readiness; some objectives require paid tiers, tenant permissions or additional prerequisites.

| Domain (exam weight) | Topic coverage planned | Lab IDs |
|---|---|---|
| Identity and governance (20–25%) | Entra users, groups, attributes, licensing, guests and password self-service | L01-01 |
| Identity and governance | Built-in role definitions, scoped assignments and interpreting access | L01-02 |
| Identity and governance | Policy compliance, resource locks, tagging and group administration | L01-03, L01-04 |
| Identity and governance | Management-group hierarchy and subscriptions | L01-05 |
| Identity and governance | Budgets, alerts and Advisor-based cost review | L01-06 |
| Storage (15–20%) | Account configuration, redundancy and encryption | L04-01 |
| Storage | SAS authorization, stored policies and key management | L04-02 |
| Storage | Firewalls and network access controls | L04-03, L02-05, L02-06 |
| Storage | Blob container configuration, access tiers, lifecycle, soft deletion and versions | L04-04 |
| Storage | Object replication | L04-05 |
| Storage | File shares, identity permissions, snapshots and file-share recovery | L04-06 |
| Storage | Storage Explorer and AzCopy data operations | L04-07 |
| Compute (20–25%) | ARM/Bicep interpretation, modifications, deployment, export and conversion | L08-03 |
| Compute | VM creation, encryption at host, sizing, disks and supported moves across groups, subscriptions or regions | L03-01, L03-02, L03-03 |
| Compute | Availability sets, zones and scale sets | L03-04 |
| Compute | ACR, ACI and Container Apps; sizing/scaling | L03-05, L03-06 |
| Compute | App Service plans, app deployment, scaling and slots | L03-07 |
| Compute | App Service custom DNS, TLS, network integration and backup | L03-08 |
| Virtual networking (15–20%) | VNets, subnets, addressing, peering, custom routes and connectivity diagnosis | L02-01, L02-03, L02-08 |
| Virtual networking | NSG/ASG configuration and effective security rules | L02-02 |
| Virtual networking | Bastion-based administration | L02-04 |
| Virtual networking | Service endpoints and private endpoints | L02-05, L02-06 |
| Virtual networking | Azure DNS and internal/public load balancing; backend diagnosis | L02-07, L02-08 |
| Monitoring and maintenance (10–15%) | Metrics, diagnostics, log queries and analysis | L05-01, L05-02, L05-03 |
| Monitoring and maintenance | Alert rules, action groups and alert processing | L05-04 |
| Monitoring and maintenance | VM, storage and network insights; Network Watcher and Connection Monitor | L05-05, L02-08 |
| Monitoring and maintenance | Recovery Services vault, Backup vault and protection policies | L06-01 |
| Monitoring and maintenance | Backup and restore, reports and alerts | L06-02, L06-03 |
| Monitoring and maintenance | Site Recovery replication and secondary-region failover | L06-04 |

## Career-ready extensions

These complement, rather than replace, exam study. No independent exam weight is assigned to them here.

| Area | Planned references |
|---|---|
| VM patching, extensions and images | L03-09 |
| Azure CLI and PowerShell | L08-01, L08-02; use in core labs |
| Terraform and operations automation | L08-04, L08-05, L08-06 |
| AVD and FSLogix | L07-01 through L07-05 |
| Troubleshooting and integrated infrastructure projects | T01–T12 and P01–P05 |

## Updating this matrix

When a lab is documented, executed or validated, update [the progress tracker](PROGRESS.md) first. Revisit mapped objectives individually: validation of one task does not automatically establish all mapped skills. Record untested substeps and separate design-only work from verified execution. Reconcile objective changes with the current Microsoft source.
