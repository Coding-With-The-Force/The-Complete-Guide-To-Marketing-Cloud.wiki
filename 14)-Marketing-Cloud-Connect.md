### What is Marketing Cloud Connect?  

If you were unaware, Marketing Cloud is technically a completely separate product from Core Salesforce (Sales, Service Cloud, etc). They live in totally separate worlds basically. Marketing Cloud Connect is a really simple way to connect Marketing Cloud to Core Salesforce. It allows you to pull in data from Core SF into Data Extensions, to create new data in Core SF from Journey Builder and more. All you need to do is install [this managed package](https://help.salesforce.com/s/articleView?id=sf.mc_co_install_marketing_cloud_connect.htm&type=5) in Core SF and setup a handful of things we'll go through below. 

The only VERY UNFORTUNATE drawback to Marketing Cloud Connect is that all of its custom functionality in Core SF is ONLY available in SF Classic, not Lightning, lmao so ridiculous...  

***

### How to Setup Marketing Cloud Connect  

I could go through every single step here, but this is one I'll defer to Salesforce's docs on. They're very thorough and guide you through every single step, HOWEVER, _**if you are using a gov cloud instance for Core SF, there is a very good chance this WILL NOT WORK!**_ If you start setting up marketing cloud connect on a gov cloud org and it's just breaking non-stop, just stop, create a case SF support and they'll fix it for you. There is no other way to get around the issues you will likely have.

[Help docs explaining how to setup Marketing Cloud Connect](https://help.salesforce.com/s/articleView?id=sf.mc_co_connect_the_clouds.htm&type=5)  
[Trailhead outlining how to setup MC Connect here](https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-connect/get-started-with-mc-connect?trail_id=administer-marketing-cloud&trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator)