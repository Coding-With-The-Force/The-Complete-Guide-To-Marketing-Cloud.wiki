### CAN-SPAM Act  

The US CAN-SPAM Act gives all email recipients the right to have you stop emailing them and it can result in large penalties if you don't abide by this law. Marketing Cloud processes unsubscribe requests for you so that you remain compliant with it. However, commercial and transactional emails are treated differently so MC gives you the option to differentiate between them.  

[Check out the FTC's CAN-SPAM Compliance Guide Here](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business).  
[You can also learn more about the CAN-SPAM Act (as well as many others) in this Trailhead](https://trailhead.salesforce.com/content/learn/modules/us-privacy-law-basics?trail_id=learn-privacy-and-data-protection-law).   

***

### Content Detective  

Before you send out an email, it's in your best interest to run the [content detective tool](https://help.salesforce.com/s/articleView?id=sf.mc_es_run_content_detective_new_creation_tools.htm&type=5) in Marketing Cloud to make sure that your email won't accidentally set off any spam triggers when an email hits a contacts inbox. 

To run the tool, you need to be in Email Studio and on the Content tab, then, click the drop down next to the email that you would like to run content detective on and you should see an option for "Content Detective" in the list that displays. Check out the image below for more info:  

![content detective example](https://github.com/Coding-With-The-Force/Marketing-Cloud-Admin-Exam-Guide/blob/main/images/ContentDetective.JPG)  

***

### Text Versions of Emails  

Many consumers still use set their inboxes to text only emails. Make sure to carefully consider the layout and the content in the text version of your emails as well.  

***  

### Preview and Test Sends  

Before you start sending your emails out to the whole wide world, make sure to preview and test their sends. You can do so in Email Studio, in the Content Tab by Clicking the drop down arrow to the right of your email you've built. Check out the image below for an example:  

![Preview and Test Link in Content Builder](https://github.com/Coding-With-The-Force/Marketing-Cloud-Admin-Exam-Guide/blob/main/images/PreviewAndTest.JPG)  

***  

### IP Warming  

Wonderful IP Warming, what the hell does this mean? Well, when you have a Marketing Cloud instance created for you, you are given a set of "Sending IP addresses" which have never been used before (IP stands for Internet Protocol by the way). Inbox Service Providers (ISP's) are naturally suspicious of brand new IP's sending email en masse to people. So, you need to build up a sending history over the course of ~30 days by sending email in small volumes from your new IP addresses. It is suggested that during this period of time you focus on sending email to your most active and engaged subscribers. This is because the initial days are the basis for the ISP's to determine your IP's sending reputation. 

There's obviously so much more on this topic, and you can find [more info here that goes over all of the best practices and suggestions for IP Warming](https://help.salesforce.com/s/articleView?id=sf.mc_es_ip_address_warming.htm&type=5).  

***  

### Send Authentication Package (SAP)  

This is something you (unfortunately) need to purchase from Salesforce to enable, however the Sender Authentication Package gives you the following capabilities when emailing from Marketing Cloud:  

1) Private Domain - This product assigns a domain used to send email. This domain acts as the From address for your email sends. Marketing Cloud authenticates your email sends using the Sender Policy Framework (SPF), Sender ID, and DomainKeys/DKIM authentication.  

2) Account Branding - This product brands your account with your chosen authenticated domain. It also modifies link and image wrapping and removes all references to Marketing Cloud in favor of your authenticated domain. 
 
3) Dedicated IP Address - This product assigns a unique IP address to your account. All email sent from your account via Marketing Cloud uses this IP address, which represents most of your sending reputation.  

4) Reply Mail Management - This product controls the replies you receive from your subscribers. You can assign filters for out-of-office messages and manual unsubscribe requests.

It's highly suggested you leverage this to make sure your emails are more recognizable by consumers, especially if you are a larger brand.  