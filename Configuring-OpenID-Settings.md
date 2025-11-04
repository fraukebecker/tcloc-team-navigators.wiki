
## Configuring OpenID Settings

### Overview
This step lets you set up secure login for your custom Joule domain using your company's identity system. You do this to ensure only authorized users can access Joule while maintaining single sign-on across your applications.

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

**Select Grant Types**

| Grant Type | Use For |
|------------|---------|
| Authorization Code | Standard authorization flow |
| Authorization Code / Enforce PKCE (S256) | Enhanced security authorization flow |

> **Note: Optional Certificate**
>   - If you have multiple certificates, select one under Identity Provider Certificate
>   - *Tip:* Remove old certificates you no longer use

6. **Save Configuration**
   - Click "Save"
   - You'll see "Application [name] updated"


