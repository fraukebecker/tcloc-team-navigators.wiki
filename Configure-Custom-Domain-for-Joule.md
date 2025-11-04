## Configure Custom Domain for Joule

#### Difficulty Level: Intermediate

> ### **Important Note: Before You Start**  
> Check you have these roles:
> - Custom Domain Administrator
> - Subaccount administrator
> 
> You need both roles to complete the setup.

---

### Steps to configure a custom domain for Joule
1. Log in to Custom Domain Manager
2. Follow the domain configuration steps
3. Add your custom domain as a trusted domain in the Joule BTP account

>_**For more information:** [Manage Reserved and Custom Domains](https://help.sap.com/docs/custom-domain/custom-domain-manager/manage-reserved-and-custom-domains?version=Cloud)_

---

### If you need to become a **Custom Domain Administrator:**
Follow these steps [found here](https://help.sap.com/docs/custom-domain/custom-domain-manager/initial-setup)


 ### If you need to become a **Subaccount Administrator:** 
 1. Go to SAP BTP Cockpit → your subaccount  
 2. Open **Instances and Subscriptions** tab  
 3. Subscribe to **Custom Domain Manager**

>![SAP BTP Cockpit showing the Instances and Subscriptions tab where you subscribe to Custom Domain Manager](https://community.sap.com/legacyfs/online/storage/blog_attachments/2022/05/instances-subscriptions-2.png)
---

## Add Trusted Domain in SAP BTP

1. Go to your subaccount → **Security Settings**
2. Click **+ (Add)**
3. Enter the host name (example: `https://store.example.com`)
4. Click **Save**

>**Note:** Total length of all trusted domains cannot exceed 2048 characters
>
>**Related information:** [Configure Trusted Domains for Multi-environment Subaccounts](https://help.sap.com/docs/btp/sap-business-technology-platform/configure-trusted-domains-for-sap-authorization-and-trust-management-service?version=Cloud)
---
