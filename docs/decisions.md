# Design Decisions

| Decision | Why | Alternative considered |
|---|---|---|
| Assign roles to groups, not individual users | Access is easier to manage and audit as people join, leave or change jobs | Assigning roles to each user directly |
| Separate dev and prod resource groups | Each environment can have its own access and protection | One shared resource group |
| Give developers Contributor on dev only | They can do their work without any access to prod | Contributor on the subscription |
| Give auditors Reader at the subscription | One assignment covers every current and future resource group | Reader on each resource group separately |
| Use Contributor for cloud admins, not Owner | They can manage resources but can't give other people access | Owner on both resource groups |
| Allow only Canadian regions | Keeps resources in Canada, as a Canadian public-sector organization might require | No region restriction |
| Require an `Environment` tag | Makes it possible to filter resources and track costs by environment | Relying on people to remember to add tags |
| Use a Delete lock, not Read-only | Prod still needs normal updates, but shouldn't be deleted by accident | Read-only lock |
| Use built-in roles and policies | They meet the requirements and are maintained by Microsoft | Custom roles and policies |
| Use clear prefixes in names (`rg-`, `grp-`, `nsg-`) | Shows what something is at a glance, and resource groups can't be renamed later | Short names such as `dev` and `prod` |
