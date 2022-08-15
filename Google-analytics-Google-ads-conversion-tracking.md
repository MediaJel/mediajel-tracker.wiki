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
![image](https://user-images.githubusercontent.com/105661586/179479730-41389b21-9578-49b1-ada1-990b2817d054.png)
    * Goal setup:
        * Set Goal setup to “Custom”
![image](https://user-images.githubusercontent.com/105661586/179479771-1804f216-451f-46b1-900f-872568300a7c.png)
![image](https://user-images.githubusercontent.com/105661586/179479843-774639dc-53f6-4be3-9691-f28455d5d738.png)
        * Set Goal name to “Purchases (All)”
        * Set Goal type as “Event”
    * Setting of Goal details:
        * Set “Category” to “Purchase”
        * Set “Action” to “Purchase”
        * Set “Label” to “Purchase”
        * Set “Value” to “Greater than” 0                      
![image](https://user-images.githubusercontent.com/105661586/179480208-5548975f-3dd8-4cb6-a237-aada855f7981.png)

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
![image](https://user-images.githubusercontent.com/105661586/179480571-95078aa2-264e-48c5-9906-b7e876259549.png)
![image](https://user-images.githubusercontent.com/105661586/179480594-91566fc7-2e4e-4ab7-a9bb-3c2f7ca6de06.png)


5. At this point, it’d be best for you to publish the changes for testing. Use the UTM urls provided by the Paid search team to test if transactions happened. 
6. To check if UA is tracking everything correctly navigate back to the client’s Google analytics account. Go to Realtime > Conversions (To check conversions)
![image](https://user-images.githubusercontent.com/105661586/179480689-b8dc6ecd-471b-4c35-906a-fada0aa9bbbc.png)
7. After you are getting some “Goal hits” for your recently created goal, that means Goal tracking has been implemented properly. To check if the “Conversion value” (I.E. Transaction total is implemented correctly. Navigate to Conversions > Goals > Overview
![image](https://user-images.githubusercontent.com/105661586/179480743-ca15be03-b31b-47e8-b464-4ed219ae33d8.png)
8. Navigate to Google ads and import the google analytics goal. First search for the Google ads account
![image](https://user-images.githubusercontent.com/105661586/179480786-6b0f5ed3-862f-43f8-abe0-6e4eadc16fd2.png)
9. Then navigate to “Tools and settings” > “Measurement” > “Conversions” 
![image](https://user-images.githubusercontent.com/105661586/179480836-90621522-5ead-4346-9db5-497791705020.png)
10. Click the “New conversion” button
![image](https://user-images.githubusercontent.com/105661586/179480899-9a900f58-aacd-4210-af10-fe91da29bfb6.png)
11. Select “Import then Select the “Google analytics (UA)” option
![image](https://user-images.githubusercontent.com/105661586/179480927-2637125b-1104-43e7-bb02-a9d9cb046d87.png)
12. You should see a table with the “Purchases (All)” conversion at this point. Currently the table is empty since I’ve already imported it. 
![image](https://user-images.githubusercontent.com/105661586/179480977-dffd98ad-61e7-4140-8af8-3078d80e48d9.png)
13. If everything was implemented correctly, you should see something like this. Please wait for at least 2 days for conversions to come in.
![image](https://user-images.githubusercontent.com/105661586/179481031-855767ef-b6bd-47fc-ad66-12ae7e1b04cc.png)
14. Ensure that the conversion is configured correctly via these settings. Note: The settings can be found if you click the name of the conversion action. In our case we would click the conversion action named “Purchases (All) (All Web Site Data)”:
![image](https://user-images.githubusercontent.com/105661586/179481071-70c9a9fd-c79b-44aa-b03e-9b2625c4eb3f.png)


## Tracking conversions via Google Ads Conversion tags

1. Go to ads.google.com with your manager account & navigate to the client
![image](https://user-images.githubusercontent.com/69985528/184193309-42398318-e524-4389-a969-3fa76132d31d.png)

2. On the top toolbar go to `tools and settings` > `conversions` > `New conversion action` > `Website`
![image](https://user-images.githubusercontent.com/69985528/184193522-b9e4e434-f022-4f1d-8772-4b4fe367ce7b.png)

3. Enter the website URL and click `Scan`
![image](https://user-images.githubusercontent.com/69985528/184193396-8a130be7-bd4d-4e82-b9c0-6cbc57f5b371.png)

4. Scroll down & click on "Add conversion action manually"
![image](https://user-images.githubusercontent.com/69985528/184195513-8e5d3322-f2f4-47ea-a5cb-aac360f13db2.png)

5. Setting Conversion action details
  * Set "Goal and action optimization" to Purchase
  * Set "Conversion Name" to "Purchase
  * Set "Value" to "Use different values for each conversion"
  * Set "Count" to "Every"
  * Set "Attribution model" to either "Data-drive" or "Last Click" (Ask Ops)
  * Click "Done"

![image](https://user-images.githubusercontent.com/69985528/184195852-df901c78-b5f0-402a-8031-ce9c9bc2f8d9.png)
![image](https://user-images.githubusercontent.com/69985528/184196083-d4991249-f251-4f36-80eb-5ab4352711af.png)

6. Click "Save and continue"
![image](https://user-images.githubusercontent.com/69985528/184196157-8e8f7f05-11c9-4934-abed-b71b88fecedd.png)

7. Click on "Use Google Tag Manager" if GTM container is available. You should see the Conversion ID here. Take note of these values
![image](https://user-images.githubusercontent.com/69985528/184196450-767dfd1e-0a61-4a19-a5b3-56c64ea22fc2.png)


8. Go to the GTM container of the designated site & create a "Tag"
  * Set "Tag" name to "Google ads Purchase"
  * Set "Tag type" to "Google Ads Conversion Tracking"
  * Set "Conversion ID" to label provided on step 7
  * Set "Conversion Label" to value provided on step 7
  * Set "Conversion Value" to a custom GTM variable that contains the transaction order value
  * Set "Transaction ID" to a custom GTM variable that contains the transaction ID
  * Set "Currency Code" to "USD"
  * Set "Trigger" to a custom GTM trigger of when the transactions occures (Transaction order value & transaction ID must be present in the data layer here)

![image](https://user-images.githubusercontent.com/69985528/184197125-03a9fb88-7fcf-4b3c-b8b6-d30e38eb8adf.png)

9. Do some testing & Go back to `ads.google.com` under the same account you created the conversion action when following this guide
  * You should see your conversion action here `Purchase` with 0 `All conv.` and 0 `All conv. value`
  * Check back in the following days (Around 24 - 48 hours)  if the numbers increase
  * If numbers increase, then everything is implemented correctly
  * If numbers still stay at 0, you've made a mistake.
![image](https://user-images.githubusercontent.com/69985528/184197974-17ff55bd-f7c4-4815-8d1b-28090a2f1260.png)

  



## FAQ:

Q: Where can you check the UTM urls of an ad campaign?

A: Navigate to the ads account of the client. Click on Campaigns > Select the "Campaign Name" from the table > Click "Asset groups" > Click "Edit assets" > Check the "Final URL" field value. That would be the UTM url for the given ad creative.

Q: Why are there discrepancies between Google ads & Google analytics?

Given scenario User sees our ad > User clicks our ad > Log off … > 1 week later, user decides to google CloudCannabis > buys something

A: Google analytics - NOT COUNT AS A CONVERSION
   Google Ads - COUNT AS A CONVERSION

Q: Google ads differences of "Results" column, "Conversions" column, and "All Conv." column

A: https://support.google.com/google-ads/answer/12007894#resultvsconv/allconv

Q: Google analytics goal does not show up in Google ads when importing?


