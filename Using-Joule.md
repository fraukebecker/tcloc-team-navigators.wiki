# *WORK IN PROGRESS*

# How to Activate and Start a Conversation with Joule

This procedure guides you through enabling Joule and asking your first question.

_Prerequisites: You have access to an SAP application with Joule integrated (e.g., SAP S/4HANA Cloud)._

### 1. Activate Joule:

* Navigate to your user profile or settings within your SAP application.

* Locate the "Joule" or "Digital Assistant" settings.

* Toggle the switch to the "On" position.

> **Note: Logout**  
> Logging out of any SAP application automatically logs you out of Joule across all applications. This Single Logout (SLO) is a security feature.

>Configue Log Out [Link coming soon!]

### 2. Open the Chat Panel:

* Look for the Joule icon (a spark or chat bubble) in the application's header bar.

* Click the icon to open the chat panel.

![Joule Single Logout Diagram](https://help.sap.com/doc/3fdd7b321eb24d1b9d40605dce822e84/CLOUD/en-US/loio94cc9740853141c8b197f2269637883c_HiRes.png)

*Picture 1: A picture of Joule's chat panel*

### 3. Ask a Question:

* Type your question or request in the chat input field using natural language.

* Press <kbd class="keyword key key">Enter</kbd> to submit your question. Joule will generate a response based on the context you provide it.

> **Note: Conversation Expiration**  
> Your chat will automatically end after 8 hours of inactivity. To start a new chat, select the <kbd class="keyword key key">New Conversation</kbd> button in the notification you receive

![Joule Conversation Expiry Screen](https://help.sap.com/doc/3fdd7b321eb24d1b9d40605dce822e84/CLOUD/en-US/loioa22b3fb10f0242f8b86be0fe1467873f_LowRes.png)

*Picture 2: Joule conversation expiration notification with button to start a new conversation*

# Configuring our Custom Domain for Joule

Configure a custom domain to integrate Joule seamlessly into your company's digital environment.

## 1. Getting Started

This procedure guides you through the prerequisites and planning steps to help you configure a custom domain to allow Joule to be served from your company's domain.

### Subscribe to the Custom Domain Manager

To use the Custom Domain Manager:

1. Go to your subaccount in the SAP BTP cockpit
2. Open the **Instances and Subscriptions** tab  
3. Subscribe to the Custom Domain Manager

For setup details, see: Custom Domain Manager documentation - Initial Setup [MAKE THIS A HYPER LINK LATER!]

> **Note: Prerequisites**  
> _You must be a_ **subaccount administrator** _in order to subscribe to the_ **Custom Domain Manager** _for the Joule BTP account._
> _You must be a_ **Custom Domain Administrator** _to perform the following steps._

## 2. Configure a Custom Domain

1. Log in to the Custom Domain Manager with your credentials
2. Follow the custom domain configuration procedure
3. Add the custom domain as a trusted domain in the Joule BTP account

For configuration details, see: Manage Reserved and Custom Domains [MAKE THIS A HYPER LINK LATER!]

## 3. Configure Trusted Domain in SAP BTP

To add and configure a trusted domain:

1. Go to your subaccount and choose **Security Settings**
2. Choose **+ (Add)**
3. Enter the host name for the trusted domain (example: `https://store.example.com`)
4. Save your entries

> **Note**  
> _The total length of all trusted domains cannot exceed 2048 characters.._

For more information, see: Configure Trusted Domains for Multi-environment Subaccounts [MAKE THIS A HYPER LINK LATER!]

----

## 4. OpenID Configurations in the SAP Identity Authentication Tenant

To configure OpenID for Joule authorization:

1. Sign in to the SAP Cloud Identity Services administration console
2. Under **Applications and Resources**, choose **Applications**
3. Select or create the Joule application
4. Choose the **Trust** tab
5. Under **SINGLE SIGN-ON**, choose **OpenID Connect Configuration**
6. Enter these communication settings:

   - **Name**: Provide a name of your choice
   - **Redirect URIs**: Add redirection URIs (up to 20)
   - **Front-Channel Logout URIs**: Optional (up to 20)
   - **Back-Channel Logout URI**: Optional (up to 20)

7. **Optional**: Under **Identity Provider Certificate**, select certificate if needed
8. Select these grant types:
   - **Authorization Code**
   - **Authorization Code / Enforce PKCE (S256)**
9. Save your selection

**Note:** Search for applications by name or create new ones if needed.

For more information, see: OpenID Connect Application Configurations

----

## Integrating Joule into Applications Using Custom Domains

### Configure the Trusted Domain in SAP BTP

To allow Joule to work with your custom domain:

1. Go to your subaccount and choose **Security Settings**
2. Choose **+ (Add)**
3. Enter the host name for the trusted domain (example: `https://store.example.com`)
4. Save your entries

**Prerequisites:** You need a subaccount administrator role

**Notes:**
- The total length of all trusted domains cannot exceed 2048 characters
- Include port numbers if needed (example: `https://axyz01.sap.test.cust:44380`)
- Changes take approximately 2 hours to activate

For more information, see: Configure Trusted Domains for Multi-environment Subaccounts







