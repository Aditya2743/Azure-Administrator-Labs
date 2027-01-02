# Azure Administrator Labs

Personal learning portfolio for Azure infrastructure administration and AZ-104 preparation. Labs are planned until completed and validated; this repository does not claim enterprise deployments.

## Start here

- [Roadmap](ROADMAP.md): 12-week suggested sequence and catalog of 50 lab targets, 12 troubleshooting exercises and 5 integrated projects.
- [AZ-104 coverage matrix](AZ104-COVERAGE.md): maps the Microsoft exam objectives to planned work; mapping does not mean mastery or completion.
- [Progress tracker](PROGRESS.md): tracks actual documentation, execution and validation separately.
- [Lab template](templates/lab-template.md) and [incident template](templates/incident-template.md): formats for reproducible, safe exercises.

**Baseline:** 0 of 50 labs validated, 0 of 12 scenarios validated, 0 of 5 projects validated. Two labs (L01-01 and L01-02) are documented but untested; all other entries are planned; no Azure resources have been deployed or tested as part of the repository foundation.

## Learning roadmap

| Module | Focus | Planned labs | Status |
|---|---|---:|---|
| [Identity and governance](01-identity-governance/README.md) | Entra ID, RBAC, Azure Policy, locks and tags | 6 | Partial: 2 documented (untested) |
| [Networking](02-networking/README.md) | VNets, subnets, NSGs, peering, DNS and connectivity | 8 | Planned |
| [Compute](03-compute/README.md) | VM provisioning, disks, availability and patching | 9 | Planned |
| [Storage](04-storage/README.md) | Storage accounts, Azure Files, Blob, SAS and access controls | 7 | Planned |
| [Monitoring](05-monitoring/README.md) | Azure Monitor, alerts, Log Analytics and KQL | 5 | Planned |
| [Backup and recovery](06-backup-recovery/README.md) | Azure Backup, restore testing and disaster recovery | 4 | Planned |
| [Azure Virtual Desktop](07-avd/README.md) | Host pools, session hosts, application groups and workspace | 5 | Planned |
| [Automation](08-automation/README.md) | Azure CLI, PowerShell, Terraform, ARM and Bicep | 6 | Planned |
| [Troubleshooting](09-troubleshooting/README.md) | VM access, networking, permissions and performance | 12 scenarios (separate) | Planned |

Integrated projects are listed in the roadmap and tracker, but their implementation directories will only be added as work begins. AVD, Terraform and advanced troubleshooting are career-oriented extensions; they are not separate AZ-104 exam domains.

## Lab documentation standard

Record objectives, architecture, prerequisites, deployment steps, validation, troubleshooting, cleanup and sanitized evidence. Use the lab ID from the roadmap in the implementation folder (for example, `02-networking/L02-01-vnet-subnets/`). Include Azure Portal steps and relevant CLI/PowerShell commands; include ARM/Bicep or Terraform where appropriate. Mark configuration or scripts as untested until run in an authorized lab.

### Safe lab workflow

1. Use a personal or explicitly authorized disposable lab subscription and resource group, not employer/client infrastructure. Check tenant, subscription, permissions, region, quota and licensing.
2. Estimate charges with [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) and establish a budget/alerts. A budget alert is not a hard spending limit. Scale down, deallocate or remove unused resources; disks, vaults, networking and other dependencies can retain costs.
3. Prefer scoped identities, least privilege and private access; never expose RDP/SSH broadly. Use synthetic data and disposable accounts. Do not deploy expensive services merely to tick a box.
4. Review the deployment plan, then validate in the sandbox. Clearly distinguish expected output from actual evidence. Record date, outcomes and limitations before marking a lab validated.
5. Remove only resources created for the lab after inspecting scope and dependencies; verify deletion and residual charges. Follow the lab-specific cleanup sequence for backups, locks and replicated resources.

Never commit credentials, customer data, private keys, live SAS URLs, personal identifiers, real employer infrastructure details or Terraform state. The [ignore rules](.gitignore) are a safeguard, not a secret scanner: inspect staged changes and redact evidence before committing. If an actual secret is accidentally published, rotate or revoke it immediately and address exposed history.

## Reference

[Microsoft AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) — use the latest applicable exam outline before scheduling the exam.

This repository is a personal study and interview-preparation record, not Microsoft certification or proof of enterprise deployments.
