# **You need the following:**

-  Need Shopify Store Access – this will be provided by the Client.
-  Mediajel Tag – this will be generated using the Mediajel Dashboard.
-  Liquid M Tag – this will be provided by Ben Malone or Hannah Pruett

# **Mediajel Tag**
1.	Log in to mediajel.io
2.	Go to Display>”wrench” icon>Universal Tag

![Shopify1](https://user-images.githubusercontent.com/99343995/214860551-89c0182b-3547-4063-9be1-f0006566e97c.jpg)

![Shopify2](https://user-images.githubusercontent.com/99343995/214861729-94ffee11-dc8d-47ab-852c-265bc027cabc.jpg)

3.	Fill up Ecommerce Cart Provider and App Id. Ecommerce Cart Provider can be acquired by right clicking the app then View page source. Then search for Cart Provider on the app by choosing from the dropdown on the Ecommerce Cart Provider (dashboard). For App Id, copy the client URL without https:// and ".com". Click Generate and copy the tag.

![Shopify3](https://user-images.githubusercontent.com/99343995/214862133-003a3818-f7a7-4140-899c-17be0590ed0d.jpg)

4.	Add the generated Mediajel Tag with the provided tag below. Sometimes there can be two Cart Providers for Shopify. In this case it is meadow for the "theme.liquid" and shopify for "additional tag".

### **(Liquid M script)**
```javascript
<script type="text/javascript">(function(c,d){var a=document.createElement("script");a.type="text/javascript";a.async=!0;a.src="https://tracking.lqm.io/odin/handle_sync.js?seg=BEHCOD9f4o2asg6lBXKCUg&gdpr="+("1"===c?"1":"0")+"&gdpr_consent="+(d?encodeURIComponent(d):"")+"&cb="+(new Date).getTime();var b=document.getElementsByTagName("script")[0];b.parentNode.insertBefore(a,b)})();</script>
```

### **(Mediajel Tag script)**
```javascript
<script src='https://tags.cnna.io/?appId=[add App Id here]&environment=[add Cart Provider here]'> </script>
```


# Shopify Procedure
1.	Log in to Shopify Store: https://www.shopify.com/
2.	Go to Order Store>Themes>Ellipsis (3 dots)>Edit code

![Shopify4](https://user-images.githubusercontent.com/99343995/214867623-a7ce0d1f-c915-4759-b971-bcf4fe9549fd.jpg)

3.	On theme.liquid add the Mediajel (Dashboard) tag and Liquid M tag before </head>. Then click Save on the upper right.

![Shopify5](https://user-images.githubusercontent.com/99343995/214868263-9f390f7c-7dba-440f-a71d-adc9435b5aaa.jpg)

4.	For the Additional script, go back to the Shopify homepage and click Settings (bottom part of menu). From Settings, go to Checkout and Accounts>Scroll down to Order Status Page and add the second tag to Additional script text box. Then click Save on the bottom part of the page.

### (Mediajel Tag script)
```javascript
<script src='https://tags.cnna.io/?appId=[add App Id here]&environment=[add Cart Provider here]'> </script>
```
### (Liquid M script)
```javascript
<script type="text/javascript">(function(c,d){var a=document.createElement("script");a.type="text/javascript";a.async=!0;a.src="https://tracking.lqm.io/odin/handle_sync.js?seg=BEHCOD9f4o2asg6lBXKCUg&gdpr="+("1"===c?"1":"0")+"&gdpr_consent="+(d?encodeURIComponent(d):"")+"&cb="+(new Date).getTime();var b=document.getElementsByTagName("script")[0];b.parentNode.insertBefore(a,b)})();</script>
```


![Shopify6](https://user-images.githubusercontent.com/99343995/214868699-3ec0f8c1-ba13-4692-aef4-098bbd681465.jpg)

![Shopify7](https://user-images.githubusercontent.com/99343995/214868724-95a7812b-2363-4d82-8b29-d0cea739444c.jpg)

![Shopify8](https://user-images.githubusercontent.com/99343995/214868745-83382a58-5b89-420f-9803-efe70b338a90.jpg)


The script for Check out should be similar like this: 
```javascript
<!-- SM Services eCommerce Attribution START -->
  {% if first_time_accessed %}
  window.Shopify.checkout.liquid_order_name = {{ order.order_number }}
  <script src='https://tags.cnna.io/?appId=[APP_ID HERE]&environment=shopify'> </script>
{% endif %}
  <script type="text/javascript">(function(c,d){var a=document.createElement("script");a.type="text/javascript";a.async=!0;a.src="https://tracking.lqm.io/odin/handle_sync.js?seg=G9LaNcbHQ7aAy6uSrwv9SA&gdpr="+("1"===c?"1":"0")+"&gdpr_consent="+(d?encodeURIComponent(d):"")+"&cb="+(new Date).getTime();var b=document.getElementsByTagName("script")[0];b.parentNode.insertBefore(a,b)})();</script>
  <!-- SM Services eCommerce Attribution END -->
```

5.	To Test if the tag integration is working you need to do the following:

   a. Create a query on Snowflake – 
```sql
    select *
    from "DATA_COLLECTION_DB"."SNOWPLOW"."COMMERCE_TRANSACTIONS"
    where APP_ID like any ('%[add your App ID here]%')
    order by COLLECTOR_TSTAMP desc
```

   b. Install Snowplow addin to Chrome and test if page view is showing up. It must show “collector.dmp.cnna.io”, sometime there can be multiple providers.

![Shopify9](https://user-images.githubusercontent.com/99343995/214870046-4aa99f5b-53b3-4ff0-aa6b-db506249c242.jpg)

   c. If possible, create a test transaction by going to the page and fill up a test transaction. 
    
NOTE: you need to specify on the Comment that it is a TEST transaction. 

For Example: THIS IS A TEST TRANSACTION, DO NOT PROCESS.

   d. It takes about 2-4 hours from the time you entered the tags to reflect on the snowflake database.
