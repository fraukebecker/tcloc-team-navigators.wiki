# A BTP global account
is the top-level organizational entity in the SAP Business Technology Platform that represents a customer's commercial contract and relationship with SAP. It is used for centralized management and does not host applications directly; instead, it acts as a management container for resources, licenses, and subaccounts. 
## Key Concepts
### Contract Realization: 
The global account is where the terms of your SAP contract (whether it's a consumption-based model like the SAP BTP Enterprise Agreement, or a subscription-based model) are realized and managed.
### Entitlements and Quotas: 
All purchased services and their associated quotas (the right to use a certain amount of a service) are assigned at the global account level. The global account administrator is then responsible for distributing these entitlements and quotas to the various subaccounts.
### Hierarchical Structure: 
The global account is at the top of a hierarchy. Below it are optional directories (for grouping subaccounts for management and governance) and then subaccounts.
### Centralized Management: 
It is the central place for high-level administration, including managing global members (administrators), monitoring overall usage and costs, and ensuring compliance with licensing.
### Region and Environment Independent: 
Unlike subaccounts, which are associated with a specific cloud provider and geographical region (e.g., AWS in Europe, Azure in the U.S. East), the global account itself is not tied to a specific region or development environment (like Cloud Foundry or ABAP).
Single Point of Billing: All BTP consumption across the entire organization rolls up to the global account for unified billing purposes.