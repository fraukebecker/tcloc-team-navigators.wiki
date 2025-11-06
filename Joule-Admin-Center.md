# Joule Admin Centre
_Target users: Tenant administrators_
<!-- Looks good to me-->
## Summary
The Joule Admin Center is a tenant-specific user interface for customers within the SAP Business Technology Platform (BTP). It enables customers' administrators to customize select Joule configurations. For more information, refer to role assignments in BTP, see [Define a Role Collection](https://help.sap.com/docs/btp/sap-business-technology-platform/define-role-collection?version=Cloud) and [Assigning Role Collections to Users or User Groups](https://help.sap.com/docs/btp/sap-business-technology-platform/assigning-role-collections-to-users-or-user-groups?version=Cloud).

Find the Joule Admin Center here: **BTP Cockpit** > **Subaccount Overview** > **Instances and Subscriptions**

## Detailed Overview

The customer's tenant administrator can see the Joule configurations that are available for customization for the Joule assistant in the respective tenant.

Currently, the following configurations are supported for customization:

* System Alias
* Destination Mapping

### What is a system alias?

An SAP system alias is needed as the logical name of a system connection, that is, you specify where the SAP system alias should point to. Depending on the Gateway content scenario and your system landscape, you set up the system alias. The system alias is the result of the routing for an inbound request on Gateway. It can be a remote or a local system.

If a customer can customize the destination mapping depends on the requirements from the respective SAP solutions integrated with Joule.

The following parameters are auto-populated from the Joule assistant in read-only mode:
![System Alias parameters in Joule assistant](https://github.com/fraukebecker/tcloc-team-navigators/blob/main/BTP_Joule_system_alias.png)

* **System Alias**: Placeholder name that is assigned for triggering a remote service or API from Joule in the Joule capability delivered from SAP.<br> 
* **Description**: Text that explains the purpose or functionality of the **System Alias**.<br>
* **Default Destination**: The SAP BTP destination name mapped from SAP is required to connect between Joule and the Remote service or API in the target business tenant.<br>
For example, the SAP BTP destination created in the Joule tenant communicates between the Joule tenant and S/4 tenant for creation of a sales order.

<details>
 <summary>Open to find more API details</summary>
Initially, when no <b>Custom Destination</b> is mapped by the customer, <b>System Alias</b> is mapped to the <b>Default Destination</b> provided in the SAP delivered content. The respective <b>Default Destination</b> is called during run-time to trigger the run-time service or API mapped for the respective <b>System Alias</b>.<br><br>

Once the <b>Custom Destination</b> is mapped, it is used for run-time calls to consume the remote services for the respective <b>System Alias</b>.
</details>

If the Joule assistant does not have a customer-managed System Alias then the table will be empty.<br>
![Empty Joule assistant without customer-managed System Alias](https://github.com/fraukebecker/tcloc-team-navigators/blob/main/BTP_Joule_system_alias_empty.png)

### Customer-managed system alias

The following limitations apply to customer-managed system aliases:

* Maintaining a system alias as customer managed is handled by SAP line of business and Joule content release teams based on the need.<br>
* As part of the Joule content, if the line of business teams want any system alias to be managed by customers for destination mappings, the respective content is marked accordingly to show in the Joule admin center.<br>
* A customer's tenant administrator can only manage the destination mapping for a system alias exposed from the SAP line of business content development teams and cannot add new entries manually.<br>
* No entries will be available if there is no customer managed system alias required and the customer/tenant admin has no action to take here (all destination creation and mapping are automated from the Joule booster setup and no customer changes are required).

---
### Related information:
* [Accessing the Joule Admin Center](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Accessing-the-Joule-Admin-Center)
* [Managing the destination mapping](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Managing-the-destination-mapping)
* [Resetting to default destination mapping](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Resetting-to-default-destination-mapping)