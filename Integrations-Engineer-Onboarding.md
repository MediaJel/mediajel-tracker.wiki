# Snowplow Javascript tags
## Tools required (Snowplow chrome extension) for debugging
### Recommended things to do

1. Create a new profile for your browser using the mediajel email. This make everything much more organized.
1. Add the following extensions which would help in creating and managing Tags.

* Tag Assistant Legacy (by Google)
* UET Tag Helper (by Microsoft Advertising)
* Snowplow Inspector
* Hoxx VPN Proxy

# The Mediajel tracker
## How to generate a mediajel tracker tag

1. First go to the dashboard. It is either dojo or io, dojo is much safer. 
1. Then go to orgconfig > Click your profile at the top right then MediaJelAdmin (organizations home page)
1. Click on the tracking tab at the top then new tracking tag at the right
1. Specify a name and choose a cart then save. It should show up below.
1. Click on the newly generated tag and it should have all the information needed such as App Id, Cart Platform, and the Generated Tag. On this area you can also choose to change the Name, App Id, and Cart Platform. 
![image](https://github.com/MediaJel/mediajel-tracker/assets/129032026/e962c3c9-c696-4cc3-b356-f3f98724deb6)
1. For tag installation, you can click on view instructions on the bottom part

## How to check transactions (Kibana & Snowflake)
### To check if the Tag is working (console)
1. Go to the website that has the Tag installed
1. Open the console (right click > inspect > console)
1. Check the console if there is a tag / tracker that is working
1. Another Check is to go to snowplow (same area as console > either on the far right or hidden in the ">>" button then snowplow). There should be data being passed to snowplow.

![image](https://github.com/MediaJel/mediajel-tracker/assets/129032026/f4b848c9-7763-4436-8e4f-a9363f8e6456)

# Definition of Terms
* Pixel = Tag / Universal Tag (ex. Pixel Installation = Tag Installation) 
* Environment / Cart = Website / Shop that is hosting the customer? (ex. Shopify, Woocomerce, etc...)
* Publishers = Sites and Apps and Domains
* KT = Knowledge Transfer