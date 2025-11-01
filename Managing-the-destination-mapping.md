The SAP BTP destination name mapped from SAP is required to connect betweenJoule and the Remote service or API in the target business tenant.

For example, The SAP BTP destination created in theJoule tenant communicates between the Joule tenant and S/4 tenant for creation of a sales order.

The above three details are auto populated from the Joule assistant which are read-only. The Customer admin persona can change the destination mapping for the respective System Alias if needed as per the requirements.

Having a System Alias as customer managed which enables customers to customize the destination mapping, depends on the requirements from the respective SAP solutions integrated with Joule.

If the Joule assistant does not have a customer managed System Alias then the table will be empty.

Customer Managed System Alias

*Maintaining a system alias as customer managed is handled by SAP line of business and Joule content release teams based on the need.<br>
*As part of the Joule content, if the line of business teams want any system alias to be managed by customers for destination mappings – then respective content is marked accordingly to show in the Joule admin center.<br>
*A Customer/Tenant admin can only manage the destination mapping for a system alias exposed from the SAP line of business content development teams and cannot add new entries manually.<br>
*No entries will be available if there is no customer managed system alias required and the customer/tenant admin has no action to take here (all destination creation and mapping are automated from the Joule booster setup and no customer changes are required).
