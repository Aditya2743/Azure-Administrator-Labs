# L01-01 — Entra users, groups and lifecycle

**Status: Documented (untested).** Estimated 25–35 minutes for core exercise. No actual execution or evidence.

## Scenario and architecture
Onboard a synthetic helpdesk analyst into an assigned security group without granting administrative roles or Azure resource permissions. Offboard the analyst after verification.

```mermaid
flowchart TD
 A[Authorized administrator] -->|1 Confirm sandbox tenant| T[Entra workforce tenant]
 T -->|2 Create cloud-only member| U[lab-helpdesk01]
 T -->|3 Create assigned security group| G[sg-lab-helpdesk]
 U -->|4 Verify direct membership| G
 G -->|5 Remove membership and offboard| C[Cleanup]
```

## Prerequisites and cost
Use an explicitly authorized disposable workforce tenant, never a corporate tenant. User Administrator for basic user creation; Groups Administrator or User Administrator for basic non-role-assignable group membership. Use a separate test identity and approved lab domain. No VM, paid license purchase or Azure resource deployment is required for the core directory exercise. Optional licensing and SSPR depend on existing entitlements. If no isolated tenant or permissions, perform tabletop only. If using a subscription for other labs, check Cost Management budget and alerts first; alerts are not spending caps. Do not enable paid trials.

## Portal walkthrough
1. Open https://entra.microsoft.com and verify tenant name and ID locally against your approved sandbox. Check that the proposed names are unused; stop if they collide.
2. Entra ID > Users > New user > Create new user. Enter lab-helpdesk01 with your own lab domain, display name Lab Helpdesk 01, account enabled, user type Member. Set a temporary password securely and never record it in evidence or Git. Do not assign directory roles. Save the object ID privately for cleanup.
3. Entra ID > Groups > New group. Select Security, name sg-lab-helpdesk, membership type Assigned, role-assignable No. Add only the test member. Record the new group ID privately.
4. Open the group Members view and user Groups view. Confirm direct membership and Member user type. Inspect the user's Assigned roles and verify no role was granted by this exercise. Group membership alone does not grant Azure resource access; separate IAM approval is needed.
5. Edit the synthetic user's job title to Lab Analyst and verify the updated property. Inspect audit logs for creation and membership changes if authorized.

## Optional read-only CLI verification
Run manually only in the approved tenant. Azure CLI directory commands use Microsoft Graph; your signed-in identity must already have appropriate directory read permissions. No additional consent or elevated role should be granted merely to run this check. Portal verification is sufficient if CLI access is unavailable.

```bash
TENANT="<approved-lab-tenant-id>"
USER_ID="<new-test-user-object-id>"
GROUP_ID="<new-test-group-object-id>"
az login --tenant "$TENANT" --allow-no-subscriptions
az account show --query tenantId -o tsv
# Stop unless tenant matches the approved tenant.
az ad user show --id "$USER_ID" --query '{type:userType,enabled:accountEnabled}'
az ad group member check --group "$GROUP_ID" --member-id "$USER_ID"
```

Optional Microsoft Graph PowerShell alternative (read only, delegated scopes subject to existing consent and directory permissions):

```powershell
$tenant = '<approved-lab-tenant-id>'
$userId = '<new-test-user-object-id>'
$groupId = '<new-test-group-object-id>'
Connect-MgGraph -TenantId $tenant -Scopes 'User.ReadBasic.All','GroupMember.Read.All' -ContextScope Process
Get-MgContext | Select-Object TenantId
# Stop unless tenant matches.
Get-MgUser -UserId $userId -Property Id,DisplayName
Get-MgGroupMember -GroupId $groupId -All | Where-Object Id -eq $userId
Disconnect-MgGraph
```

ARM/Bicep resource deployments are not needed: this exercise manages directory objects, not ARM resources.

## Optional extensions
- Guest lifecycle: only invite a separate test identity you own, with Guest Inviter or another approved role. Redeem the invitation, inspect Guest user type and remove the lab guest afterward. Never invite a real external contact.
- Licensing: with License Administrator or User Administrator, inspect usage location and available existing SKU in Microsoft 365 admin center > Users > Active users > test user > Licenses and apps. Assign only an explicitly approved spare entitlement; verify and remove it afterward. No purchase.
- SSPR: only in an isolated tenant with applicable licensing (Microsoft tutorial requires P1) and Authentication Policy Administrator. Inspect Entra ID > Password reset > Properties. If no existing policy would be changed or displaced, select the dedicated test group as the pilot. Use modern Authentication methods policy, not retired legacy method management. Register approved methods with the non-admin test account and use https://passwordreset.microsoftonline.com to test. Skip if licensing, permissions or isolation are insufficient. Never replace an existing pilot group or weaken authentication settings.

## Validation — expected examples, not actual results
| Check | Expected example | Actual |
|---|---|---|
| User type | Member | Not run |
| Direct group membership | true | Not run |
| Directory role grant from lab | None | Not run |
| Updated job title | Lab Analyst | Not run |
| Offboarding | User absent from active directory | Not run |

## Production-style incident investigation
Ticket: analyst cannot see expected group membership. Confirm tenant and exact user object first; duplicate display names are not proof of identity. Inspect direct membership and group type, audit log for failed updates, and allow replication time before rechecking. If the user is in the group but cannot access a VM, inspect Azure IAM assignments separately; do not grant Global Administrator or Owner. If guest invitation fails, inspect external collaboration policy and escalate rather than bypass it. If SSPR fails, check pilot scope, license and registered methods; do not change tenant-wide settings.

## Interview questions
1. Member vs Guest? Member is normally an internal directory identity; Guest normally represents an external collaborator.
2. Assigned vs dynamic membership? Assigned is explicitly managed; dynamic uses rules and has licensing requirements.
3. Directory role vs Azure RBAC? Directory administration versus authorization to Azure resources.
4. Why does group membership not automatically allow VM restart? An appropriate resource role assignment is still required.
5. How would you investigate missing membership? Verify tenant, object ID, membership type, audit event and propagation.
6. Why pilot SSPR? Limit impact and validate recovery before broader rollout.

## Cleanup and evidence
Revert only optional pilot changes and licenses created for this lab. Remove the test member from the test group; delete only the newly created group and user after checking recorded IDs and dependencies. Confirm absence from active directory. Deleted users normally remain recoverable for 30 days; do not permanently purge them for this exercise. Review audit logs and any subscription costs. Save dated, sanitized screenshots or outputs locally: redact IDs, domains, emails, passwords, tokens and real users. No evidence collected; learner confirmation pending.

## References
- [AZ-104 learning path](https://learn.microsoft.com/en-us/training/paths/az-104-manage-identities-governance/)
- [Manage users](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users)
- [Manage groups](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups)
- [Assign licenses](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users)
- [SSPR tutorial](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr)
