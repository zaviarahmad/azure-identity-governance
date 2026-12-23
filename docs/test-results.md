# Test Results

Tested on December 23, 2026. Tests 1 to 5 were run while signed in as the test user shown. Test 6 was run as the subscription Owner.

| # | Test | Signed in as | Expected | Actual | Pass? | Evidence |
|---|---|---|---|---|---|---|
| 1 | Create a network security group in dev | Dana (developer) | Allowed | Deployment completed | ✅ | [Screenshot](../screenshots/11-dev-allowed.png) |
| 2 | View resource groups | Dana (developer) | Only dev is visible | Only `rg-governance-dev` was listed | ✅ | [Screenshot](../screenshots/12-dev-denied-prod.png) |
| 3 | Create a network security group in dev | Amir (auditor) | Denied by RBAC | `AuthorizationFailed` | ✅ | [Screenshot](../screenshots/13-auditor-denied.png) |
| 4 | Create a resource in East US | Dana (developer) | Blocked by policy | Blocked with the custom policy message | ✅ | [Screenshot](../screenshots/14-region-blocked.png) |
| 5 | Create a resource with no `Environment` tag | Dana (developer) | Blocked by policy | `RequestDisallowedByPolicy` | ✅ | [Screenshot](../screenshots/15-tag-blocked.png) |
| 6 | Delete `rg-governance-prod` | Subscription Owner | Blocked by the lock | Failed because the resource group has locks applied | ✅ | [Screenshot](../screenshots/16-delete-blocked.png) |

## Notes
- Dana's role allows her to create resources in dev, so tests 4 and 5 show the policies blocking her rather than a lack of permission.
- Amir could view all resource groups through his inherited Reader role, but couldn't create anything.
- In test 5, the resource was still named `nsg-region-test` from the previous test. The region was valid, so the missing tag was the only reason it was blocked.
