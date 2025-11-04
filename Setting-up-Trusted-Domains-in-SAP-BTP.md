# Setting up Trusted Domains in SAP BTP
_Target users: SAP administrators_

## Summary
This section explains how to add, configure and save a newly created trusted domain to allow the use of single sign-on (SSO). 

## Prerequisites
Required role: Custom Domain Administrator 

## Steps
1. Go to your subaccount and choose Security Settings.
2. Choose + (Add).
3. Enter the host name for the trusted domain. For example: https://store.example.com.
4. All the trusted domains together, including their space separators, can't be more than 2048 characters.
5. Save your entries.

## Result

Trusted Domain has been set up and the custom Joule domain can now be used for application overlays.

---
### Previous:
* [Before you begin](/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Custom-Domains-for-Joule:-Before-you-begin)
* [Setting up a Custom Domain for Joule](/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Custom-Domains-for-Joule:-Setting-Up-a-Custom-Domain-for-Joule)
---
### Next:
* [Setting up OpenID in the SAP Identity Authentication Tenant]() 
---
### Related information:
* [Configure Trusted Domains for Multi-environment Subaccounts](https://help.sap.com/docs/btp/sap-business-technology-platform/configure-trusted-domains-for-sap-authorization-and-trust-management-service?version=Cloud)