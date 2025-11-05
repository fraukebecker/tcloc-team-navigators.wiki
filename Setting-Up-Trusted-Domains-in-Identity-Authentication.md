# Setting up Trusted DOmains in Identity Authentication
_Target users: SAP administrator_

## Summary

This section explains how to add the custom Joule domain as a Trusted Domain in the Identity Authentication so that you can use the Joule overlay in your applications.

## Prerequisites
Required role: Manage Tenant Configuration 

_For more information on how to assign administrator roles, see [Edit Administrator Authorizations]( https://help.sap.com/docs/identity-authentication/identity-authentication/edit-administrator-authorizations?version=Cloud)_


## Steps

1. Sign in to the administration console for SAP Cloud Identity Services.
2. Under Applications and Resources, choose the Tenant Settings tile.

   At the top of the page, you can view the administrative and license relevant information of the tenant.

   <img width="800" height="100" alt="image" src="/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20admin%20and%20licence%20info.png" /> 

3. Under Customization, choose the Trusted Domains list item.

   <img width="800" height="100" alt="image" src="/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20Trusted%20Domains.png" />

4. Press the + (Add) button.
5. Type the URL of the trusted host in the field.

>[!TIP]   
> You can either type the full name of the host or you can use the wild card * function. For example:
>  - mycompany.ondemand.com
>  - *.example.com

> [!CAUTION] 
> Be careful when using the wild card * function. Make sure that you trust the domain when you use it. <!-- According to standards, such as ANSI Z535.6 and IEC/IEEE 82079-1, the warning level "Caution" is reserved for minor injuries and goes above material damage. Unless when dealing with medical software, this usually does not apply to software. This could be something like a "Note", or "Notice" for any material damage.-->

   _For more information on using wildcards, see [Search Operators and Wildcards for Global Searches](https://help.sap.com/doc/700f9a7e52c7497cad37f7c46023b7ff/3.0.11.0/en-US/c32be8661de14b5f8fc0d30c8736a75b.html)._

6. Save your changes.

## Result
If the operation is successful, the system displays the message **Trusted Domains updated**.

 <img width="800" height="100" alt="image" src="/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20Trusted%20Domains%20Updated.png" />

---
### Related information:
* [Setting up Custom Domains for Joule](/fraukebecker/tcloc-team-navigators/wiki/Setting-up-Custom-Domains-for-Joule)