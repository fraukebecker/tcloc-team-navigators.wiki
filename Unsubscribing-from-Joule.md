# Unsubscribing from Joule
_Target users: SAP administrators_

## Summary
This section explains how to unsubscribe from Joule and delete the service instance if you no longer need them. 

> [!NOTE]
> After you delete your Joule subscription, you may not be able to resubscribe in the same subaccount. To resubscribe, you will need to either create a subscription in a subaccount that has not been used to subscribe to Joule, or raise a ticket to CA-DAS-TO.

> [!CAUTION]
> When you unsubscribe from Joule:
> 1. All new configurations will be deleted. 
> 2. All of the tenant data (persisted data) will be deleted. 
> 3. You will be unsubscribed from all services that are part of Joule setup.
> 4. You will not be able to access your assistant or the chat data.

## Prerequisites
To complete these steps you must have the role: TBC    <!-- added full sentence -->

## Steps

1. Open the [Cockpit](https://account.hana.ondemand.com/cockpit/#/home/allaccounts) of your subaccount.
2. Open your Subaccount tile. 
3. In the navigation pane on the left, click _Instances and Subscriptions_. 

    <img width="800" height="400" alt="image" src="https://github.com/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20left%20nav%20-%20instances%20and%20subscriptions.png" />
   
4. On the _Subscriptions_ tab, under the 'Applications' subheading, find the application Joule. 

    <img width="800" height="400" alt="image" src="https://github.com/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20Joule%20on%20Subscriptions%20tab.png" />

5. Under the actions menu (<img width="30" height="20" alt="image" src=" https://github.com/fraukebecker/tcloc-team-navigators/blob/main/actions.svg" />) to the right, click `Delete`.

    <img width="800" height="400" alt="image" src="https://github.com/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20delete%20action.png" />

## Result
The subscription is deleted.

<img width="800" height="400" alt="image" src="https://github.com/fraukebecker/tcloc-team-navigators/blob/main/SC%20-%20Joule%20deleted.png" />

---
### Related information:
* [Joule Onboarding Guide](https://github.com/fraukebecker/tcloc-team-navigators/wiki/Joule-Onboarding-Guide)
* [Running the Joule booster](/fraukebecker/tcloc-team-navigators/wiki/Run-Booster-for-Joule-Integration)
