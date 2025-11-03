# WORK IN PROGRESS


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

## Configure OpenID Settings

### Purpose
Set up OpenID to authorize your custom domain for Joule.

### Steps
1. **Log in to SAP Cloud Identity Services**
   - Go to the administration console

2. **Select Your Application**
   - Under "Applications and Resources", click "Applications"
   - Find your Joule application by:
     - Typing the name in the search field, or
     - Selecting it from the list
     >**Note: -Don't have an application? Create one first. [Click here to learn more](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/create-new-application?version=Cloud)**

3. **Configure OpenID Connect**
   - Click the "Trust" tab
   - Under "SINGLE SIGN-ON", click "OpenID Connect"

4. **Enter Settings**
   
   | Setting | What to Enter |
   |---------|---------------|
   | "Name" | Any name you choose |
   | "Redirect URIs" | Your application URIs (up to 20) |
   | "Front-Channel Logout URIs" | Optional: logout URIs (up to 20) |
   | "Back-Channel Logout URI" | Optional: logout URI (up to 20) |

>**Note:** For more information about the format of the redirect URIs and post logout redirect URIs, see [OpenID Connect Application Configurations](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/openid-connect-application-configurations?version=Cloud).

5. **Select Grant Types**
| Grant Type | Use For |
|------------|---------|
| `Authorization Code` | Standard authorization flow |
| `Authorization Code / Enforce PKCE (S256)` | Enhanced security authorization flow |

> **Note: Optional Certificate**
>   - If you have multiple certificates, select one under `Identity Provider Certificate`
>   - *Tip:* Remove old certificates you no longer use

6. **Save Configuration**
   - Click "Save"
   - You'll see "Application [name] updated"


