## Before you begin
_Target users: SAP administrator, customer tenant administrator_
<!-- Looks very good and inspiring, thanks -->
## Summary
The SAP Business Technology Platform (BTP) destination name mapped from SAP is required to connect between Joule and the remote service or API in the target business tenant.

Updates are reflected in Joule conversations that are started after the updates, and are not applicable for conversations that were started before the updates.

## Prerequisites
* **Rights**:`tenant_admin`
* The SAP solution that is integrated with Joule allows customization of the destination mapping.

## Steps

1. Open **joule_assistant** > **System Alias**
1. Select **Edit**.<br>
![Edit the destination for a system alias](https://github.com/fraukebecker/tcloc-team-navigators/blob/main/BTP_Joule_system_alias.png)
1. In the drop-down menu under **Custom Destination**, select the new destination.<br>
![Select new custom destination](/fraukebecker/tcloc-team-navigators/blob/main/BTP_Joule_system_alias_custom_destination.png)
1. Select **Save**.

## Result
Once the changes are successfully updated for the Joule assistant, the changes are reflected in the Admin Center as well.

---
### Related information:
* [Joule Admin Center](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Joule-Admin-Center)
* [Accessing the Joule Admin Center](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Accessing-the-Joule-Admin-Center)
* [Resetting to default destination mapping](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Resetting-to-default-destination-mapping)

