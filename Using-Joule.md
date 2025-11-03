# *WORK IN PROGRESS*

-----------------------------------------
# Joule Documentation

## Table of Contents
- [Using SAP Joule](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Using-SAP-Joule)
  - [Configure Custom Domain for Joule](#configure-custom-domain-for-joule)
  - [Integrate Joule into Applications Using Custom Domains](#integrate-joule-into-applications-using-custom-domains)
- [Using Joule with Microsoft 365 Copilot](#using-joule-with-microsoft-365-copilot)
  - [Roles and Authorizations for Joule with Microsoft 365 Copilot in Microsoft Teams](#roles-and-authorizations-for-joule-with-microsoft-365-copilot-in-microsoft-teams)
  - [Integrating Joule with Microsoft 365 Copilot](#integrating-joule-with-microsoft-365-copilot)
  - [Limitations for Joule with Microsoft 365 Copilot](#limitations-for-joule-with-microsoft-365-copilot)
- [Integrating Joule with SAP Systems](#integrating-joule-with-sap-systems)
  - [Run Booster for Joule Integration](#run-booster-for-joule-integration)

---

## Using SAP Joule
#### Difficulty: Beginner

### What Joule Does
Joule is a digital assistant that helps you work with your SAP applications using natural language.

### How to Use Joule

1. **Open Joule**
   - Click the Joule spark icon in your SAP application header
   - A welcome screen with a chat panel will open

![Image of the Joule Welcome Screen](https://help.sap.com/doc/3fdd7b321eb24d1b9d40605dce822e84/CLOUD/en-US/loio94cc9740853141c8b197f2269637883c_HiRes.png)

2. **Ask Questions**
   - Type your question in the box that says _"Write a reply..."_
   - Press Enter or click Send
   - Joule will then respond to your question
   - You can also click one of Joule's suggested actions

> **Note: Conversation Expiration**  
> Your chat will automatically end after 8 hours of inactivity. To start a new chat, select the <kbd class="keyword key key">New Conversation</kbd> button in the notification you receive

![Joule Conversation Expiry Screen](https://help.sap.com/doc/3fdd7b321eb24d1b9d40605dce822e84/CLOUD/en-US/loioa22b3fb10f0242f8b86be0fe1467873f_LowRes.png)





------------------------------------------------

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




------------------------------------------------------

## Integrate Joule into Applications Using Custom Domains

#### Difficulty: Beginner

### Purpose
Allow your application with a custom domain to work with Joule.

### Before you start
You need: **Subaccount administrator** role

### Steps
1. Go to your subaccount → "Security Settings"
2. Click "+ (Add)"
3. Enter your application's domain (example: "https://store.example.com")
4. Click "Save"

>### Important notes
>- **Character limit:** All trusted domains combined cannot exceed 2048 characters
>- **Port numbers:** Include them if needed (example: "https://axyz01.sap.test.cust:44380")
>- **Activation time:** Changes take about 2 hours to take effect

>**Note: Related information:** [Configure Trusted Domains for Multi-environment Subaccounts](https://help.sap.com/docs/btp/sap-business-technology-platform/configure-trusted-domains-for-sap-authorization-and-trust-management-service)
------------------------------------
## Using Joule with Microsoft 365 Copilot

### Difficulty: Intermediate

## Purpose
Ask questions that combine your SAP business data with Microsoft 365 information in one conversation.

## How It Works
Joule works inside Microsoft 365 Copilot Business Chat as a custom agent. You can ask questions that combine SAP data (through Joule) and Microsoft 365 data.

### Ways to Use Joule in Copilot
- Type "@Joule" in your question
- Choose Joule from the agent list

### What You Can Do
- Ask the same questions Joule answers in its web interface
- Get answers formatted for Microsoft 365 Copilot

### Current Limitations
- Some content types don't display properly in Copilot
- If content can't be shown, you'll be directed to use the Joule web client instead

**Related information:** Limitations for Joule with Microsoft 365 Copilot

## Important Notes


> ### Caution: Setup Warning:
> #### In the Joule setup booster:
>
> - Select "Microsoft 365 Copilot" in **Step 3** (select integration)
> - Do **not** select it in **Step 4** (select capabilities)

> ### Legal Considerations
>
> Microsoft 365 Copilot use follows Microsoft's terms and conditions. SAP doesn't control Microsoft's data processing or legal compliance. You are responsible for deciding if Microsoft 365 Copilot meets your legal requirements.
> 
> Joule will notify you when Step 4 becomes available.

>### Related Information
>- [Roles and Authorizations for Joule with Microsoft 365 Copilot/Microsoft Teams](https://help.sap.com/docs/joule/serviceguide/roles-and-authorizations-for-joule-with-microsoft-365-copilot-microsoft-teams?locale=en-US&state=PRODUCTION&version=CLOUD)
>- [Integrating Joule with Microsoft 365 Copilot](https://help.sap.com/docs/joule/serviceguide/integrating-joule-with-microsoft-365-copilot?locale=en-US&state=PRODUCTION&version=CLOUD)
>- [Limitations for Joule with Microsoft 365 Copilot](https://help.sap.com/docs/joule/serviceguide/limitations-for-joule-with-microsoft-365-copilot?locale=en-US&state=PRODUCTION&version=CLOUD)
>- [Using Joule](https://help.sap.com/docs/joule/serviceguide/using-joule)
>- [Security](https://help.sap.com/docs/joule/serviceguide/security)
>- [Accessibility Features in Joule](https://help.sap.com/docs/joule/serviceguide/accessibility-features-in-joule)
>- [Monitoring and Troubleshooting](https://help.sap.com/docs/joule/serviceguide/troubleshooting)
>- [SAP Joule appInformation published on non-SAP site](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fappsource.microsoft.com%2Fen-us%2Fproduct%2Foffice%2Fwa200008645)

-----------------------------

## Roles and Authorizations for Joule with Microsoft 365 Copilot in Microsoft Teams

#### Difficulty: Beginner 

### Purpose
Understand how your existing permissions work when you use Joule through Microsoft Copilot or Teams. No new setup is required.

## How Your Access Works
Your access rights are the same whether you use Joule directly or through Microsoft 365 Copilot/Microsoft Teams. The system automatically checks your identity and permissions, ensuring you can only see and ask about data you are already authorized to access in SAP systems.

This works through a trust setup that links user identities across Microsoft Entra ID and SAP Cloud Identity Services (IAS), as described in [Integrating Joule with Microsoft 365 Copilot](https://help.sap.com/docs/joule/integrating-joule-with-sap/integrating-joule-with-microsoft-365-copilot). For more information, see [User Administration and Authentication](https://help.sap.com/docs/joule/serviceguide/user-administration-and-authentication).

In practice, this means every question you ask Joule via Copilot or Teams is processed under your user profile. You will only receive answers if you are a known and authorized Joule user.

> **Important:** There are no additional roles to be maintained for this integration. Your existing permissions are used.

### Data and Security
For detailed information on data, privacy, and security for Microsoft 365 Copilot, see: [Data, Privacy, and Security for Microsoft 365 Copilot](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fcopilot%2Fmicrosoft-365%2Fmicrosoft-365-copilot-privacy)


-----------------------------

## Integrating Joule with Microsoft 365 Copilot

#### Difficulty: Expert

### Purpose
Connect SAP Joule with Microsoft 365 Copilot to ask questions that combine your SAP business data and Microsoft 365 information in one place.

> ### Before You Start

**Be sure you have:**

- At least one SAP business system integrated with Joule (such as SAP S/4HANA Private Cloud or SAP SuccessFactors)
- Trust established between Microsoft Entra ID and SAP Cloud Identity Services, with Entra registered as the Corporate Identity Provider using OIDC
- All intended users created in the SAP Cloud Identity Services User Store
- Microsoft 365 Copilot licenses purchased and rolled out to your user base
- JouleAdmin role collection in SAP BTP

>**Note: Related information:**
>- [Configuring SAP Cloud Identity Services and Microsoft Entra ID for Joule](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fcommunity.sap.com%2Ft5%2Ftechnology-blog-posts-by-sap%2Fconfiguring-sap-cloud-identity-services-and-microsoft-entra-id-for-joule%2Fba-p%2F14105743)
>- [Getting Started with Microsoft 365 Copilot](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Fcopilot%2Fmicrosoft-365%2Fmicrosoft-365-copilot-setup)

### Configure Microsoft Entra ID for Joule Integration

#### Before you start
- You need a dedicated Microsoft Entra ID tenant for each Joule environment
- Development and production environments require separate Entra ID tenants
- For testing, use a dedicated Microsoft 365 tenant

#### Steps to configure
1. **Set up your Entra Application**
   - Use the existing application for Entra-IAS federation
   - Add the required permissions and APIs for Joule integration

2. **Follow the detailed setup guide**
   - Complete configuration using: [Enable Microsoft 365 Copilot and Teams to Pass Requests to Joule](https://help.sap.com/docs/link-disclaimer?site=[SAP-Blog-URL])

### Connect Joule to Your Microsoft 365 Tenant
#### Steps to configure

1. **Add the Microsoft 365 system in SAP BTP**
   - Go to the BTP Cockpit and navigate to your system landscape
   - Choose to add a new system
   - Select the system type "M365 Copilot for SAP Joule"
   - Enter the Microsoft 365 Tenant ID you noted down

2. **Activate the integration**
   - **New Joule setup:** Activate this integration when running the Joule Booster
   - **Existing Joule setup:** Include the newly created system in your existing formation via the BTP cockpit

> **Note: Important:** Joule is powered by Generative AI. Always review its output before use. Do not enter sensitive personal data or any other personal information you do not wish to be processed.

### Install the SAP Joule App in Microsoft 365

#### Steps to Install

   - Go to the Microsoft 365 Admin Center
   - Find and install the SAP Joule app
   - After installation and setup, it may take up to two hours for the Joule agent to appear and become accessible in Microsoft 365 Copilot Chat

> #### Note: Important Information
>
> **Data Responsibility Notice:** SAP does not control the data processed by Microsoft 365 Copilot. The decision to use this service is the customer's responsibility, and all use is subject to the terms of the agreement between the customer and Microsoft.

----------------------------

## Limitations for Joule with Microsoft 365 Copilot

#### Difficulty: Beginner

### Purpose
Understand what content and features work differently when using Joule inside Microsoft 365 Copilot. You may be directed to the Joule web client for certain types of content.

### Current Limitations

| Limitation | What You Will See | What You Can Do |
|------------|-------------------|-----------------|
| **Chat Post Size** | Limited to approximately 28 KB per post | For longer responses, use the Joule web client |
| **Lists and Tables** | Only the first 10 items are displayed | A message will direct you to Joule for the complete list |
| **SAP Icons** | Icons from SAP are not displayed | You will see placeholder text or alternative formatting |
| **Image Formats** | Only PNG and JPEG images can be shown in Teams | SVG images will not be visible |
| **Media Files** | Adaptive Cards only support files from SharePoint or OneDrive | Upload media to these services before using in cards |
| **Card Actions** | Limited to a maximum of 6 actions per card | Cards with more actions will not display all options |
| **Advanced Cards** | Analytical and calendar cards cannot be displayed | Use the Joule web client to view this content |

> **Note: Key Points to Remember**
>
>- If you see only partial data, check the Joule web client for complete information
>- Use PNG or JPEG format for images in Microsoft Teams
>- Store media files in SharePoint or OneDrive for use in Adaptive Cards
>- Complex visualizations and interactive features require the Joule web client


-----------------------

## Run the Joule Setup Booster

#### Difficulty: Medium

### Purpose
Quickly configure your SAP systems to work with Joule using an automated setup tool.

### Before You Start
- You need administrator access to your SAP BTP subaccount
- Ensure your target SAP systems (like SAP S/4HANA Cloud) are running and accessible
- Have your system connection details ready

### Steps to Run the Booster

1. **Access the Booster Tool**
   - Log in to the SAP BTP Cockpit
   - Navigate to your subaccount
   - Open the Boosters section

2. **Select and Start the Booster**
   - Find the "Enable Joule" booster
   - Click Start to begin the setup process

3. **Follow the Guided Configuration**
   - Complete each step as prompted by the system
   - Provide required system information when asked
   - Review the configuration summary

4. **Complete the Setup**
   - Click Finish to execute the configuration
   - Wait for the booster to complete the automated setup

### What to Expect After Completion
- Your SAP systems are now connected to Joule
- You can start asking Joule questions about your business data
- The booster has configured all necessary technical settings automatically

> **Important Note:** Configuration changes may take some time to become fully active across all systems.

