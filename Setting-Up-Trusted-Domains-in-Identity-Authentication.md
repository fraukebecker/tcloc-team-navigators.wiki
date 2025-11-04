# Before you begin 
_Target user: SAP administrator_

## Summary

This section contains instructions on how to add the custom Joule domain as a Trusted Domain in the Identity Authentication.

_For more information on setting up Trusted Domains, see [Configure Trusted Domains](https://help.sap.com/docs/identity-authentication/identity-authentication/configure-trusted-domains?version=Cloud)._


## Prerequisites
Required role: Manage Tenant Configuration 

_For more information on how to assign administrator roles, see [Edit Administrator Authorizations]( https://help.sap.com/docs/identity-authentication/identity-authentication/edit-administrator-authorizations?version=Cloud)_


# Setting up a Trusted Domain
1. Sign in to the administration console for SAP Cloud Identity Services.
2. Under Applications and Resources, choose the Tenant Settings tile.

   At the top of the page, you can view the administrative and license relevant information of the tenant.

   <img width="800" height="360" alt="image" src=" https://github.com/fraukebecker/tcloc-team-navigators/blob/main/Trust_config.jpg" /> 

   _[placeholder for screenshot showing admin and licence-relevant information]_
3. Under Customization, choose the Trusted Domains list item.

   <img width="800" height="360" alt="image" src=" https://github.com/fraukebecker/tcloc-team-navigators/blob/main/Trust_config.jpg" />

   _[placeholder for screenshot showing Trusted Domains item in Customization list]_
4. Press the + (Add) button.
5. Type the URL of the trusted host in the field.

   You can type either the full name of the host or you can use the wild card * function.

   _For more information on using wildcards, see [Search Operators and Wildcards for Global Searches](https://help.sap.com/doc/700f9a7e52c7497cad37f7c46023b7ff/3.0.11.0/en-US/c32be8661de14b5f8fc0d30c8736a75b.html)._

> [!CAUTION]
> Be careful when using the wild card * function. Make sure that you trust the domain when you use it.

  <!-- ### <img width="30" height="20" alt="image" src=" https://github.com/fraukebecker/tcloc-team-navigators/blob/main/caution.svg" /> Caution 
Be careful when using the wild card * function. Make sure that you trust the domain when you use it.

Examples:
mycompany.ondemand.com
*.example.com -->

6. Save your changes.

## Result
If the operation is successful, the system displays the message **Trusted Domains updated**.

 <img width="800" height="360" alt="image" src=" https://github.com/fraukebecker/tcloc-team-navigators/blob/main/Trust_config.jpg" />

_[placeholder for screenshot showing Trusted Domains updated message]_

### Related information
* [Setting up Custom Domains for Joule](/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Custom-Domains-for-Joule)