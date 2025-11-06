_Target users: Tenant administrators_
<!-- Looks good, tanks Frauke-->
## Summary
Tenant administrators can reset to the **Default Destination**, if required, which maps the **System Alias** to the **Default Destination** that is provided from SAP. The **Custom Destination** mapping gets cleared.

## Prerequisites

* **Roles**: SAP administrator, customer tenant administrator<br>
* **Rights**:`tenant_admin`
* The Business Technology Platform (BTP) destination in the Joule tenant must be available or created with the respective **Default Destination** name.

## Steps
1. Open **joule_assistant** > **System Alias**
1. In the **Action** column of the system alias, select **Reset to default**.<br>
![Reset custom destination to default](/fraukebecker/tcloc-team-navigators/blob/main/BTP_Joule_system_alias_reset_default.png)

## Result
The **Custom Destination** cell gets cleared and the destination mapping is reset to default.

## Example
![Reset to default destination](https://github.com/fraukebecker/tcloc-team-navigators/blob/main/BTP_Joule_system_alias.png)

---
### Related information:
* [Joule Admin Center](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Joule-Admin-Center)
* [Accessing the Joule Admin Center](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Accessing-the-Joule-Admin-Center)
* [Resetting to default destination mapping](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Resetting-to-default-destination-mapping)