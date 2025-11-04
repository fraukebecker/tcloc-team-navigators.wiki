# Setting up OpenID in the SAP Identity Authentication Tenant
_Target users: SAP administrators_

## Before you begin
### Summary
This section explains how to set up OpenID in the SAP Identity Authentication Tenant so that users can log in with the same email and password they use for other applications (single sign-on).

### Prerequisites
Required role:

## Steps
1. Sign in to the administration console for SAP Cloud Identity Services.
2. Under Applications and Resources, choose the Applications tile.
3. Choose the application that you want to edit.

> [!TIP]
> Type the name of the application in the search field to filter the list items, or choose the application from the list on the left. Specify the application name for Joule.
> If you don’t have a created application in your list, you can [create one](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/create-new-application?version=Cloud).

4. Choose the Trust tab.
5. Under SINGLE SIGN-ON, choose OpenID Connect Configuration.
6. Manually enter the communication settings negotiated between Identity Authentication and the client.

   | **Setting** | **Description** |
   --- | --- 
   | Name (mandatory) | Enter the name you have chosen |
   | Redirect URIs (mandatory) | Add up to 20 redirection URIs to which the response can be sent |
   | Front-Channel Logout URIs (optional) | Add up to 20 URIs which will be requested for logout |
   | Back-Channel Logout URI (optional)| Add up to 20 URIs which will be requested for logout |

7. Optional: (If you added second signing certificate in tenant settings) Under Identity Provider Certificate, choose the certificate to be used.

> [!NOTE]
> When you update the default identity provider certificate to replace the old one, you should delete the old certificate.

8. Select the following Grant Types:

   | **Grant Type** | **Notes** |
   --- | --- 
   | Authorization Code | For the authorization code flow |
   | Authorization Code Authorization Code / Enforce PKCE (S256) | For the authorization code flow with PKCE |

9. You must select the grant type for each flow. You can deselect any grant types that the application does not require.
10. Save your selection. 

> [!IMPORTANT]
> Remember to configure trust on the client side. 

## Result

Once the application has been changed, the system displays the message `Application <name of application> updated`.

---
### Previous:
* [Before you begin](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Custom-Domains-for-Joule#before-you-begin)<br>
* [Setting up a Custom Domain for Joule](/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Custom-Domains-for-Joule:-Setting-Up-a-Custom-Domain-for-Joule)<br>
* [Setting up Trusted Domains in SAP BTP](/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Trusted-Domains-in-SAP-BTP)<br>
---
### Related information:
* [Format of redirect and post-logout redirect URIs](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/openid-connect-application-configurations?version=Cloud)
* [Configuring trust](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services/oidc-trust-configure-openid-connect-application-for-authorization-code-flow?q=openid)
