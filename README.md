# Azure Identity & Governance

Access control and governance for a small simulated organization in Azure, built in the Azure portal and tested by signing in as different users.

![Architecture diagram](docs/architecture.png)

## Scenario
A small fictional organization is moving to Azure. Before anyone deploys anything, it needs to control who can access resources, enforce basic rules, prevent accidental deletion and keep costs visible.

## What I built

| Area | Configuration |
|---|---|
| **Identity** | 3 test users in 3 Microsoft Entra ID security groups |
| **Access (RBAC)** | Built-in roles assigned to groups, following least privilege |
| **Azure Policy** | Resources allowed only in Canada Central and Canada East, and an `Environment` tag required |
| **Resource lock** | Delete lock on the production resource group |
| **Cost control** | CA$10 monthly budget with alerts at 50% and 90% actual, and 100% forecasted |

### Access model

| Group | Role | Scope |
|---|---|---|
| `grp-developers` | Contributor | `rg-governance-dev` |
| `grp-cloud-admins` | Contributor | `rg-governance-dev` and `rg-governance-prod` |
| `grp-auditors` | Reader | Subscription (inherited by all resource groups) |

## Results
All six tests behaved as expected. Full details are in [test results](docs/test-results.md).

| Test | Result |
|---|---|
| Developer creates a resource in dev | Allowed |
| Developer looks for prod | Not visible |
| Auditor creates a resource | Denied by RBAC |
| Resource created outside Canada | Blocked by policy |
| Resource created without a tag | Blocked by policy |
| Owner deletes the prod resource group | Blocked by the lock |

**Policy blocking a deployment to East US:**

![East US deployment blocked by policy](screenshots/14-region-blocked.png)

**Auditor denied when trying to create a resource:**

![Auditor denied by RBAC](screenshots/13-auditor-denied.png)

## Implementation walkthrough
1. **Users and groups:** created three users and put each in a group based on their job. ([users](screenshots/02-users.png), [groups](screenshots/03-groups.png))
2. **Resource groups:** separated dev and prod so each could have its own access and protection. ([resource groups](screenshots/04-resource-groups.png))
3. **RBAC:** assigned roles to the groups at the narrowest scope that fit the job. ([dev](screenshots/05-rbac-dev.png), [prod](screenshots/06-rbac-prod.png), [subscription](screenshots/07-rbac-subscription.png))
4. **Azure Policy:** assigned two built-in policies with custom messages for blocked users. ([locations](screenshots/08-policy-locations.png), [tag](screenshots/09-policy-tag.png))
5. **Resource lock:** added a Delete lock to prod. ([lock](screenshots/10-lock.png))
6. **Budget:** set up a monthly budget and three alerts. ([budget](screenshots/01-budget.png))
7. **Testing:** signed in as the developer and the auditor to confirm what each could and couldn't do.

The reasoning behind each choice is in [design decisions](docs/decisions.md).

## Challenges and solutions

**The wrong directory.** My student subscription was in my college's Entra directory, where I'm not an administrator. I used a separate account with its own directory so I could manage users and groups properly.

**A developer couldn't deploy at first.** The deployment form reported that resource providers weren't registered. On a new subscription, services have to be registered first, and a Contributor on one resource group can't do that. I registered `Microsoft.Network`, `Microsoft.Compute` and `Microsoft.Storage` as the subscription owner, and the deployment worked.

**A policy that didn't match its name.** My "Canada only" policy first allowed only Canada Central. A review of the assignment showed the mismatch, so I added Canada East.

## What I learned
- RBAC controls **who** can act, while Azure Policy controls **what** is allowed to exist. They fail with different errors: `AuthorizationFailed` and `RequestDisallowedByPolicy`.
- Access is inherited downward, from the subscription to its resource groups.
- Tags on a resource group are not automatically applied to the resources inside it.
- Locks apply to everyone, including the Owner, until someone removes them.
- Budgets send alerts but don't stop spending.

## Limitations
- This is a lab environment, not a production deployment.
- I tested by signing in as the developer and the auditor. The cloud admin role was assigned but not tested by signing in.
- Everything was configured in the portal. At a larger scale, I'd define it as code so it's repeatable and reviewable.

## Cleanup
1. Delete the lock on `rg-governance-prod`.
2. Delete both resource groups.
3. Delete the two policy assignments.
4. Remove the Reader role assignment from the subscription.
5. Delete the budget.
6. Delete the three groups and three test users.

## Tools
Azure Portal, Microsoft Entra ID, GitHub, Draw.io

*Subscription IDs, object IDs and account details are redacted in all screenshots.*
