# L01-02 — RBAC scopes and access troubleshooting

**Status: Documented (untested).** No execution, evidence or learner confirmation. Allow 45–60 minutes.

## Scenario and architecture
A sandbox operator can read VM-A but cannot restart it. A change ticket approves restart of VM-A only, not VM-B. Compare built-in roles and inheritance before choosing a narrowly scoped assignment.

```mermaid
flowchart TD
 U[Test operator] -->|1 Sign in| E[Entra ID]
 E -->|2 Access token| A[Azure Resource Manager]
 A -->|3 Evaluate role and scope| R[RBAC]
 R -->|4 Approved operation| V[VM-A]
 R -->|5 No restart permission| B[VM-B]
```

## Prerequisites and cost
Use two existing disposable VMs in an authorized lab resource group, a separate test user without inherited write access, and an administrator with roleAssignments/write and delete permissions at the relevant scope. Azure CLI or Az PowerShell, separate browser sessions, approved maintenance window and budget alert. RBAC itself has no additional charge; VM compute, disks and networking may incur charges. Check pricing and stop if not authorized. No premium Entra license required for ordinary RBAC; PIM is optional and licensing dependent. Never use production VMs.

## Portal walkthrough
1. Administrator: select correct tenant/subscription, open VM-A > Access control (IAM) > Check access, select test user. Repeat for VM-B and inspect inherited roles at group/subscription scopes. Stop if operator already has write access.
2. If necessary assign Reader at the disposable resource group only, recording assignment ID. In a separate operator session verify both VM details are readable. Inspect restart permissions using IAM; only attempt restart of disposable VM-A if authorized, expecting AuthorizationFailed at baseline.
3. At VM-A IAM > Add role assignment, inspect Virtual Machine Contributor and Reader. VM Contributor grants more than restart, so do not grant it for a restart-only ticket. For a strict restart-only ticket use the custom role below (career extension); if custom roles are prohibited, stop and request an approved role rather than widening access.
4. Create custom role at the lab resource group as assignable scope, with VM read and restart actions only. Assign it to the test user at VM-A resource scope, not the group. Refresh operator login after propagation.
5. Check access on both VMs. Restart VM-A only during approved lab window. Do not restart VM-B: inspect effective assignments to confirm no restart permission. Record activity log result and compare power state after VM-A restart.

## CLI (untested; run manually only in authorized sandbox)
Set variables to your lab values. Administrator session:
```bash
SUB="<lab-subscription-id>"
RG="<disposable-resource-group>"
OP="<test-user-object-id>"
az account set --subscription "$SUB"
az account show --query '{subscription:id,tenant:tenantId}'
A=$(az vm show -g "$RG" -n vm-a --query id -o tsv)
B=$(az vm show -g "$RG" -n vm-b --query id -o tsv)
SCOPE="/subscriptions/$SUB/resourceGroups/$RG"
az role assignment list --assignee "$OP" --scope "$A" --include-inherited --include-groups -o table
az role assignment list --assignee "$OP" --scope "$B" --include-inherited --include-groups -o table
az role definition list --name "Virtual Machine Contributor" --query '[0].permissions'
```
If no existing read access, assign Reader at the disposable group and save the returned ID. Inspect existing assignments first; never remove pre-existing assignments.
```bash
az role assignment create --assignee-object-id "$OP" --assignee-principal-type User --role Reader --scope "$SCOPE" --query id -o tsv
```
Create a local role JSON with a unique name (replace placeholders; do not commit real IDs):
```json
{
  "Name": "Lab VM Restart Only",
  "IsCustom": true,
  "Description": "Read and restart an approved lab VM",
  "Actions": ["Microsoft.Compute/virtualMachines/read", "Microsoft.Compute/virtualMachines/restart/action"],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": ["/subscriptions/<lab-subscription-id>/resourceGroups/<disposable-resource-group>"]
}
```
```bash
az role definition create --role-definition ./role.json
az role assignment create --assignee-object-id "$OP" --assignee-principal-type User --role "Lab VM Restart Only" --scope "$A" --query id -o tsv
```
Save returned assignment ID locally. Operator session (separate CLI profile, interactive login, set same subscription and RG):
```bash
az vm show -g "$RG" -n vm-a --query id
# Only after approval and role propagation:
az vm restart -g "$RG" -n vm-a
```
Admin checks activity log and both scopes again. Never test a restart against VM-B.

## PowerShell alternative (untested)
Use instead of CLI writes, not in addition. Connect-AzAccount interactively, set context, and inspect:
```powershell
Set-AzContext -SubscriptionId $sub
$a = (Get-AzVM -ResourceGroupName $rg -Name vm-a).Id
$b = (Get-AzVM -ResourceGroupName $rg -Name vm-b).Id
Get-AzRoleAssignment -ObjectId $op -Scope $a -ExpandPrincipalGroups
Get-AzRoleAssignment -ObjectId $op -Scope $b -ExpandPrincipalGroups
Get-AzRoleDefinition -Name 'Virtual Machine Contributor'
New-AzRoleDefinition -InputFile ./role.json
New-AzRoleAssignment -ObjectId $op -RoleDefinitionName 'Lab VM Restart Only' -Scope $a
```
In separate operator context, use Restart-AzVM -ResourceGroupName $rg -Name vm-a only after approval. ARM/Bicep alternative: resource-scoped Microsoft.Authorization/roleAssignments with deterministic GUID based on resource ID, principal ID and role definition ID; preview before deploying. Not needed for this manual incident drill.

## Validation (expected examples, not actual results)
| Check | Expected | Actual |
|---|---|---|
| Baseline VM-A read | Success | Not run |
| Baseline restart | AuthorizationFailed | Not run |
| VM-A approved restart | Activity log Succeeded | Not run |
| VM-B effective restart access | No grant | Not run |
| After rollback | Original permissions restored | Not run |

## Troubleshooting
- AuthorizationFailed: inspect exact action, scope, principal object ID and tenant; check inherited/group roles and deny assignments.
- Role not visible: verify assignable scope and role definition creation; refresh session after propagation.
- Restart fails despite authorization: inspect activity log for locks, policy, VM state or provider error; do not grant Owner as a workaround.
- Unexpected VM-B access: stop, investigate inherited/group assignments; do not remove unrelated access.
- Escalate if role creation is prohibited or access cannot be isolated.

## Interview questions
1. Role definition vs assignment? Definition lists permissions; assignment binds identity and scope.
2. Why not Contributor at group? It expands privileges to unrelated resources.
3. Does NotActions deny other roles? No; it subtracts from that role's Actions, not other grants.
4. Entra role vs Azure RBAC? Directory administration vs Azure resource authorization.
5. How to distinguish RBAC from VM fault? Check error action/scope and activity log before guest OS diagnostics.

## Cleanup and evidence
Administrator removes only newly created assignments by their recorded IDs (Portal IAM > Role assignments > select exact assignment > Remove). Remove the custom role only after confirming no remaining assignments and that it was created for this lab. Restore original access and verify both scopes. Deallocate or delete only lab-owned resources under separate approval; inspect disk/network residual costs. Save dated, redacted IAM and activity log evidence locally; omit IDs, emails, tokens and employer data from public commits. No evidence collected; learner confirmation pending.

References: [AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104), [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview), [Custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles), [CLI role assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-cli).
