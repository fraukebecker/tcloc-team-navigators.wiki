# Before you begin 
**[Intended user: text/icon TBC]**

_For more information on setting up Trusted Domains, see [Configure Trusted Domains](https://help.sap.com/docs/identity-authentication/identity-authentication/configure-trusted-domains?version=Cloud)._

## Summary

This section contains instructions on how to add the domain of the integration product as a trusted domain in the Identity Authentication.

## Prerequisites
Required role: Manage Tenant Configuration 

_For more information on how to assign administrator roles, see [Edit Administrator Authorizations]( https://help.sap.com/docs/identity-authentication/identity-authentication/edit-administrator-authorizations?version=Cloud)_


# Setting up a Trusted Domain

## Steps

1. Sign in to the administration console for SAP Cloud Identity Services.
2. Under Applications and Resources, choose the Tenant Settings tile.

   _At the top of the page, you can view the administrative and license relevant information of the tenant._

   _[add screenshot highlighting admin and licence-relevant info]_

3. Under Customization, choose the Trusted Domains list item.

   _[add screenshot highlighting Trusted Domains in Customization list]_

4. Press the + Add button.

   _[add screenshot highlighting + Add button]_

5. Type the URL of the trusted host in the field.

   _You can type either the full name of the host or you can use the wild card * function._

### <img width="40" height="25" alt="image" src="https://github.com/fraukebecker/tcloc-team-navigators/blob/main/caution.svg" /> Caution
    Be careful when using the wild card * function. Make sure that you trust the domain when you use it.

    See the examples:
    mycompany.ondemand.com 
    *.example.com

  _For more information on using wildcards, see [Search Operators and Wildcards for Global Searches](https://help.sap.com/doc/700f9a7e52c7497cad37f7c46023b7ff/3.0.11.0/en-US/c32be8661de14b5f8fc0d30c8736a75b.html)._

6. Save your changes.

   _[add screenshots highlighting the points above]_

## Result
If the operation is successful, the system displays the message “Trusted Domains updated”.

_[add screenshot showing message]_

TBC