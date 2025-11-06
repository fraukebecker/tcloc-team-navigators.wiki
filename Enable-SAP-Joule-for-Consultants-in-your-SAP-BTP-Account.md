_Target Users: SAP consultants_  <!-- added target users -->

# Enabling SAP Joule for Consultants in your SAP BTP Account

## Summary <!-- changed to summary to match other wiki pages and tempaltes -->

This page explains how to activate and configure the SAP Joule AI assistant, enabling them to provide AI-powered support to their clients.  <!-- added overview section -->

<img width="532" height="306" alt="Image, with Joule you can save one and a half hours a day and increase productivity forty percent" src="https://github.com/user-attachments/assets/ed7d5cd2-8bd0-447b-850c-55dd7f2a171b" />  <!-- added alt text for accessibility -->

## Prerequisites   <!-- added heading for consistency with other wiki pages and tempaltes -->

* Access to the BTP Cockpit.
* Access to the BTP Global Account.

## Steps 

### Enabling SAP Joule for Consultants   <!-- changed heading to keep consistent -->

1. Go to the ***BTP Cockpit*** with your web browser.  
2. Check if your global account has the “***Joule***” and “***SAP Joule for Consultants***” entitlements.  
3. ***Create a new subaccount***. Select region EU 10 or EU 11.  
4. In the subaccount, add these service plans:
   - Joule: plan “***foundation***”
   - SAP Consulting Capability: plan “***standard-ga***”
5. Go to “***Security***” > “***Trust Configuration***.”  
6. Connect the subaccount to your company’s Identity Authentication Service (***IAS***).  
7. Go to “***Instances and Subscriptions***” in your subaccount. Click “***Create***.”  
8. Choose service “***SAP Consulting Capability***” and the plan “***standard-ga***.”  
9. Check your “***System Landscape***” to make sure the SAP Consulting Capability is set up.  
10. Run the “***Setting Up Joule***” booster in the global account. Pick only SAP Consulting Capability as product.  
11. Go to “***Security***” > “***Role Collections***” in the subaccount.  
12. Create a role collection. Add the role “***end_user***.”  
13. Create a user group named “***SAP_JOULE_END_USER***.” Add the users who will use Joule.
14. Go to the ***SAP for Me portal***. Raise a ***support ticket***. Give:
    - Component: CBC-AIX
    - Your SAP Cloud Identity Services tenant URL
    - PUPM package: SAP Joule for Consultants
    - Subaccount ID
15. When the ticket is confirmed, go to ***SAP Cloud Identity Services*** > “***Users & Authorizations***” > “***Groups***.”  
16. Find or make the group “***SAP_JOULE_END_USER.***” Add users who need Joule access.  
17. Go back to the ***BTP Cockpit***. Select your Joule instance.
18. ***Log in*** with your IAS credentials.  
19. If you see “***The service is up and running***,” add “***/joule***” at the end of your browser’s URL and press Enter. The Joule UI should appear.

## Result
If you have followed all the steps correctly, the Joule UI should now be visible.

<!-- added Result heading and moved last step down as result -->

***For more information, watch the video below.***

[![youtube video titled How Joule Simplifies SAP Consulting to Drive Business Transformation](https://img.youtube.com/vi/EsONzsrSFQI/0.jpg)](https://www.youtube.com/watch?v=EsONzsrSFQI)  <!-- added video thumbnail and alt text -->

---
### Related information:
* [SAP Joule for Consultants](https://github.com/fraukebecker/tcloc-team-navigators/wiki/SAP-Joule-for-Consultants)
* [Getting started with SAP Joule for Consultants](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Getting-started-with-SAP-Joule-for-Consultants)
* [Provisioning SAP Joule for Consultants](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Provisioning-SAP-Joule-for-Consultants)
  * [Prerequisites and requirements](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Prerequisites-and-requirements)
  * [Creating a BTP Global Account](https://github.com/fraukebecker/tcloc-team-navigators/wiki/How-to-create-a-BTP-Global-Account)
* [Using SAP Joule for Consultants](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Using-SAP-Joule-for-Consultants)
