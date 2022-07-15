# Google Ads/Google analytics conversion tracking:

Instruction set on how to set up Google analytics/Google ads conversion tracking

## Pre-requisites:
- GTM account access 
- Google analytics account access
- Google ads account access
- Ensure that the Google analytics & Google ads accounts are linked correctly
- UTM urls for the ad campaign to test transactions
- Note: Ensure UTM urls persist until checkout

The most efficient way to go about this would be to implement conversion tracking on the menus the UTM Urls redirect to. We need to at least ensure that Google ads/Google analytics conversion tracking is implemented correctly on the menus that the UTM url leads you to. The scope of the conversion tracking should include all the menus the UTM urls redirect to, this is considered the bare minimum in case implementing conversion tracking for all the menu urls of a client is not feasible


There are 3 methods to implement conversion tracking, each with their own side-effects:

- Tracking conversions via Google analytics goals (Universal Analytics)
- Tracking conversions via Google ads conversion tags
- Tracking conversions via Google analytics ecommerce tags (NOT USUALLY IMPLEMENTED)

## Tracking conversions via Google analytics goals (UA)

1. Ensure prerequisites are fulfilled
2. Go to the Google Analytics account of the client
3. Create a Google analytics goal (Admin > View > Goals)
    * Goal setup:
        * Set Goal setup to “Custom”
        * Set Goal name to “Purchases (All)”
        * Set Goal type as “Event”
    * Setting of Goal details:
        * Set “Category” to “Purchase”
        * Set “Action” to “Purchase”
        * Set “Label” to “Purchase”
        * Set “Value” to “Greater than” 0
4. Go to Google tag manager. At this point we’ll implement a GTM UA tag to track conversions for our created goal.
    * Create a “Variable” to represent the transaction total of a purchase
    * Optionally, create a “Variable” to represent the transaction ID of a purchase
    * Create a “Trigger” for when a purchase happens
    * Finally, create a “Tag” of type “Google Analytics: Universal Analytics”
        * Set “Category” to “Purchase”
        * Set “Action” to “Purchase”
        * Set “Label” to “Purchase
        * Set “Value” to “{{TRANSACTION_TOTAL}}”, where {{TRANSACTION_TOTAL}} was the variable you created on 5.a.
        * Set the “Trigger” to the trigger you created for a purchase on 5.c
        * Set Non-Interaction Hit to “True”
        * Check the checkbox “Enable overriding settings in this tag”
        * Provide the Tracking ID. The tracking ID is the UA view ID that’s usually in this format (UA-XXXXXXXXX-X)
5. At this point, it’d be best for you to publish the changes for testing. Use the UTM urls provided by the Paid search team to test if transactions happened. 
6. To check if UA is tracking everything correctly navigate back to the client’s Google analytics account. Go to Realtime > Conversions (To check conversions)
7. After you are getting some “Goal hits” for your recently created goal, that means Goal tracking has been implemented properly. To check if the “Conversion value” (I.E. Transaction total is implemented correctly. Navigate to Conversions > Goals > Overview
8. Navigate to Google ads and import the google analytics goal. First search for the Google ads account
9. Then navigate to “Tools and settings” > “Measurement” > “Conversions” 
10. Click the “New conversion” button
11. Select “Import then Select the “Google analytics (UA)” option
12. You should see a table with the “Purchases (All)” conversion at this point. Currently the table is empty since I’ve already imported it. 
13. If everything was implemented correctly, you should see something like this. Please wait for at least 2 days for conversions to come in.
14. Ensure that the conversion is configured correctly via these settings. Note: The settings can be found if you click the name of the conversion action. In our case we would click the conversion action named “Purchases (All) (All Web Site Data)”:


### Given scenario:

User sees our ad > User clicks our ad > Log off … > 1 week later, user decides to google CloudCannabis > buys something

Google analytics - NOT COUNT AS A CONVERSION
Google Ads - COUNT AS A CONVERSION


## FAQ:

Q: Where can you check the UTM urls of an ad campaign?

A: Navigate to the ads account of the client. Click on Campaigns > Select the "Campaign Name" from the table > Click "Asset groups" > Click "Edit assets" > Check the "Final URL" field value. That would be the UTM url for the given ad creative.

Q: Why are there discrepancies between Google ads & Google analytics?

Q: Google analytics goal does not show up in Google ads when importing?


