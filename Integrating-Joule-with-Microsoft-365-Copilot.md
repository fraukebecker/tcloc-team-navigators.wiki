
## Integrating Joule with Microsoft 365 Copilot

#### Difficulty: Expert

### Overview
This process connects your SAP Joule AI assistant with Microsoft 365 Copilot, allowing users to ask questions that combine data from both systems. This provides employees with a single place to get answers using both SAP business information and Microsoft 365 documents.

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