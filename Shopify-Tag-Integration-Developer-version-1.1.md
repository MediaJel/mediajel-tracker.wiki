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
<script type="text/javascript">(function(c,d){var a=document.createElement("script");a.type="text/javascript";a.async=!0;a.src="https://tracking.lqm.io/odin/handle_sync.js?seg=BEHCOD9f4o2asg6lBXKCUg&gdpr="+("1"===c?"1":"0")+"&gdpr_consent="+(d?encodeURIComponent(d):"")+"&cb="+(new Date).getTime();var b=document.getElementsByTagName("script")[0];b.parentNode.insertBefore(a,b)})();</script>

### **(Mediajel Tag script)**
<script src='https://tags.cnna.io/?appId=[add App Id here]&environment=[add Cart Provider here]'> </script>


# Shopify Procedure
1.	Log in to Shopify Store: https://www.shopify.com/
2.	Go to Order Store>Themes>Ellipsis (3 dots)>Edit code

![Shopify4](https://user-images.githubusercontent.com/99343995/214867623-a7ce0d1f-c915-4759-b971-bcf4fe9549fd.jpg)
