# References

## Rename limitations

Checked on 2026-12-15. Fabric item types keep growing, so this list may not remain exhaustive.

- SQL Database: display name is fixed at creation
  - Microsoft official repository `microsoft/skills-for-fabric`, `skills/onelake-catalog-cli/SKILL.md`
    https://github.com/microsoft/skills-for-fabric/blob/main/skills/onelake-catalog-cli/SKILL.md
  - Databases in Fabric - 7 Quickstart tips (SQL database name cannot be changed afterwards)
    https://community.fabric.microsoft.com/t5/Databases-Community-Blog/Databases-in-Fabric-7-Quickstart-tips/ba-p/4287591
- Cosmos DB: artifact renaming is not currently supported
  - Frequently Asked Questions for Cosmos DB database - Microsoft Fabric
    https://learn.microsoft.com/en-us/fabric/database/cosmos-db/faq
- PostgreSQL database: display name can't be changed
  - PostgreSQL database definition - Microsoft Fabric REST APIs
    https://learn.microsoft.com/en-us/rest/api/fabric/articles/item-management/definitions/postgresql-database-definition
- ML Model: display name cannot be changed
  - Items - Update ML Model - REST API (MLModel)
    https://learn.microsoft.com/en-us/rest/api/fabric/mlmodel/items/update-ml-model

## Naming enforcement

- Microsoft Fabric policies: Centralized governance
  https://learn.microsoft.com/en-us/fabric/governance/fabric-policies-overview
  - Policy conditions cover workspaces, security groups, sensitivity labels, recipient email domains, item types, and workspace settings.
  - Item names and naming patterns are not policy conditions, so Fabric policies cannot enforce a naming convention.
- Governance and compliance in Microsoft Fabric
  https://learn.microsoft.com/en-us/fabric/governance/governance-compliance-overview

## OneLake catalog and governance

- OneLake catalog overview
  https://learn.microsoft.com/en-us/fabric/governance/onelake-catalog
- Get started with data governance - Microsoft Fabric
  https://learn.microsoft.com/en-us/fabric/governance/get-started-with-fabric-governance
