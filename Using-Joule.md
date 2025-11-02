# *WORK IN PROGRESS*

-----------------------------------------
# Joule Documentation

## Table of Contents
- [Using SAP Joule](#using-sap-joule)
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

---

## Configure Custom Domain for Joule

#### Difficulty Level: Intermediate

> ### **Important Note: Before You Start**  
> Check you have these roles:
> - Custom Domain Administrator
> - Subaccount administrator
> 
> You need both roles to complete the setup.
-----
>
> ### If you need to become a **Custom Domain Administrator:**
>Follow these steps [found here](https://help.sap.com/docs/custom-domain/custom-domain-manager/initial-setup)
---
>
> ### If you need to become a **Subaccount Administrator:** 
> 1. Go to SAP BTP Cockpit → your subaccount  
> 2. Open **Instances and Subscriptions** tab  
> 3. Subscribe to **Custom Domain Manager**

>![SAP BTP Cockpit showing the Instances and Subscriptions tab where you subscribe to Custom Domain Manager](https://community.sap.com/legacyfs/online/storage/blog_attachments/2022/05/instances-subscriptions-2.png)

---

## Configure Custom Domain for Joule

### Steps to configure
1. Log in to Custom Domain Manager
2. Follow the domain configuration steps
3. Add your custom domain as a trusted domain in the Joule BTP account

**For more information:** [Manage Reserved and Custom Domains](https://help.sap.com/docs/custom-domain/custom-domain-manager/manage-reserved-and-custom-domains?version=Cloud)

---
## Add Trusted Domain in SAP BTP
1. Go to your subaccount → **Security Settings**
2. Click **+ (Add)**
3. Enter the host name (example: `https://store.example.com`)
4. Click **Save**

**Note:** Total length of all trusted domains cannot exceed 2048 characters

**Related information:** [Configure Trusted Domains for Multi-environment Subaccounts](https://help.sap.com/docs/btp/sap-business-technology-platform/configure-trusted-domains-for-sap-authorization-and-trust-management-service?version=Cloud)
---

## Integrate Joule into Applications Using Custom Domains

### Purpose
Allow Joule to work securely with your applications that use custom domains.

### Add Trusted Domain
1. Go to SAP BTP Cockpit → your subaccount
2. Select **Security** → **Trust Configuration**
3. Click **+ Add**
4. Enter your application domain (example: `https://app.company.com`)
5. Click **Save**

> **Note:** Changes take about 2 hours to activate.

### Configure OpenID Settings
1. Log in to SAP Cloud Identity Services admin console
2. Go to **Applications** → select your Joule app
3. Open **Trust** tab
4. Under **SINGLE SIGN-ON**, select **OpenID Connect**
5. Enter these settings:
   - **Name**: Your choice
   - **Redirect URIs**: Your application URLs (up to 20)
6. Select grant types: **Authorization Code** and **Authorization Code with PKCE**
7. Click **Save**

---

## Using Joule with Microsoft 365 Copilot

### How It Works
Joule and Microsoft Copilot work together to answer questions using both SAP data and Microsoft 365 data.

### Example Use
Ask Copilot: *"Show me Q4 sales figures and the related project plan in SharePoint"*
- Copilot gets SAP sales data through Joule
- Combines it with Microsoft project data
- Gives you one complete answer

### Requirements
- Joule license
- Microsoft 365 Copilot license
- IT administrator setup for integration

---

## Roles and Authorizations for Joule with Microsoft 365 Copilot in Microsoft Teams

### Purpose
Control who can use Joule features in Microsoft Teams.

### Available Roles
- **Joule User**: Can use Joule in Teams conversations
- **Joule Administrator**: Manages Joule settings and permissions

### How to Assign Roles
1. Contact your IT administrator
2. Request the needed Joule role
3. Administrator assigns role in your organization's user management system

---

## Integrating Joule with Microsoft 365 Copilot

### Setup Process
Your IT administrator needs to:

1. **Enable Integration**
   - Configure connection between Joule and Microsoft 365
   - Set up secure data exchange

2. **Test Connection**
   - Verify Joule can access needed SAP data
   - Ensure Copilot can call Joule services

3. **Notify Users**
   - Tell teams the integration is ready
   - Provide usage examples and guidelines

---

## Limitations for Joule with Microsoft 365 Copilot

### What Works
- Questions combining SAP and Microsoft data
- Data from connected SAP systems
- Microsoft 365 documents, emails, and chats

### What Doesn't Work
- Real-time SAP data (may have short delay)
- Some complex SAP transaction codes
- Data from non-connected SAP systems
- Personal or private Microsoft data without permissions

### Data Limits
- Large data exports may be summarized
- Historical data depends on system retention policies
- Some sensitive data may be restricted

---

## Integrating Joule with SAP Systems

### Overview
Connect Joule to your SAP business systems to answer questions about your data.

---

## Run Booster for Joule Integration

### What is a Booster?
An automated tool that quickly sets up Joule for SAP S/4HANA Cloud.

### Steps to Run Booster
1. Go to SAP BTP Cockpit → your subaccount
2. Find and open **Boosters**
3. Search for **"Enable Joule in SAP S/4HANA Cloud"**
4. Click **Start** on the booster
5. Follow the step-by-step instructions
6. The booster automatically configures everything needed

### After Booster Completes
- Your SAP S/4HANA Cloud system is ready for Joule
- Users can start asking Joule questions about your business data
- No manual configuration needed

> **Recommendation:** Use the booster for fastest setup. Manual configuration is available but takes longer.

