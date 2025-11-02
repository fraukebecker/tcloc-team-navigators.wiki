***
## Prerequisites to Prepare
### You must have, or be able to get and make, the following:

1. Have or create a Global BTP Account to manage SAP Cloud subaccounts, members, entitlements, and quotas.
2. Set up SAP Cloud Identity Services which includes Identity Authentication for login and Single Sign-On, Identity Provisioning for user data syncing, and Identity Directory for user management.
3. Ensure access to SAP BTP regions EU 10 or EU 11 (European data centers, EU 11 in Frankfurt requires specific contracts).
4. Obtain SAP AI Units which are necessary to run AI capabilities on SAP Business AI platform and can be tracked and managed via SAP tools.

***Note***: 
SAP AI Units are a way to measure and manage how much AI service you use in the SAP Business Technology Platform (BTP). They work like credits or tokens and are needed to use services such as SAP AI Core, SAP Joule, AI Foundation, and other AI or machine learning tools.
A new product, SAP Joule for Consultants (SKU: 8019164), is now available and must be purchased. Any SAP salesperson can provide the SAP AI Unit license. Please make sure you have signed the required Terms and Conditions (T&Cs) with your Account Executive (AE) before you continue.

### How to Enable SAP Joule for Consultants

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

***

#### Note
If you have any problems setting up or using Joule for Consultants, please use the Monitoring and Troubleshooting guide for help.