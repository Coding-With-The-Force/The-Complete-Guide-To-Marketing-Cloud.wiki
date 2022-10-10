### What is Email Studio  

Email Studio is where you'll be doing a good deal of your work in Marketing Cloud. Email Studio is where you will primarily do all of the tasks listed below:  

1) It's where you will build your content, whether it's email or not, via the "Content" tab which will take you to "Content Builder".  
2) It's where you will create data extensions to pull in your contact/subscriber records (or whatever data is relevant)  
3) It's where you will setup your Audiences, Lists, and Suppression Lists  
4) It's where you will setup Interactions via triggered content sends, user initiated sends, etc.  
5) Email Studio is where you can conduct A/B Testing  
6) You can also view all the data on your email sends and reports on your email sends here   

A look at Email Studio and its interface is below:  

![Email Studio Interface](https://github.com/Coding-With-The-Force/The-Complete-Guide-To-Marketing-Cloud/blob/main/images/EmailStudio.JPG)

***

### Preparing Your Account for Email Sends  

I could go in great detail here, but [this help article basically explains it all.](https://help.salesforce.com/s/articleView?id=sf.mc_es_get_started_checklist_for_email_studio.htm&type=5) Make sure to check it out and follow the suggestions in it!  

***

### Subscribers

Subscribers are essentially and Contact (or contact equivalent) that you have sent an email communication to or have been added to a list. Subscribers can be added or viewed in Email Studio in the "Subscribers" tab. 

The "All Subscribers" List that is available to you by default in MC can show you the following information about everyone you've ever sent to:  

1) Subscriber Status - View which subscriber is active, unsubscribed, held, or inactive.  
2) Subscriber Key - See each subscriber’s unique identifier in Marketing Cloud.  
3) Profile Attributes - Input relevant information about the subscriber.  
4) Preference Attributes - Know what kind of communication the subscriber prefers.  

***

### Lists

*** 

### Data Extensions  

Data Extensions are essentially database tables that hold data (in fields) about your contacts. 

*** 

### Content Builder  

**What is Content Builder?**  

Content Builder is where you'll create and upload all of the content that you will use for content sends (whether they are email based or not). You can build emails here, social content, upload images to use in your content you create and a ton more.   

**Organizing Content In Folders and with Tags**  

Content Builder can become a heaping mess that is borderline impossible to sift through unless you stay on top of organizing your content with tags and folders.  

You can create new folders to organize your content in by hovering over an existing folder in Content Builder and right clicking it. When you right click a folder, a set of actions is presented to you and one of them is to "Create Folder" click this and you will be able to create a new folder. You can see an example below:  

![Content Builder New Folder Example](https://github.com/Coding-With-The-Force/The-Complete-Guide-To-Marketing-Cloud/blob/main/images/CreateNewFolderES.JPG)  

The next best way to organize content is through meaningful tagging of your content. To tag your content, in content builder, check the boxes next to the content you would like to tag and then hit the "Tags" button in the top right. This will present a tags panel to you where you can add and remove tags on the content you have selected. A highlighted example is below:

![Email Studio Tags](https://github.com/Coding-With-The-Force/The-Complete-Guide-To-Marketing-Cloud/blob/main/images/ESTags.JPG)  

***

### Email Templates  

Email templates are an easy way to make re-usable email designs that people can use for tons of emails. Think of it as an empty canvas (or maybe not so empty in some places) or maybe like a web page that just has a ton of pre-defined divs to place content into. It can also be a completely hard-coded non flexible email, but that's less fun and less useful. 

You have two options when creating email templates "Paste HTML" or "From Existing Template". If you're not migrating from another email provider I would just suggest using the "From Existing Template" option. This allows you to pick from a huge library of really well designed templates that Salesforce provides you.  

If you are migrating from another email provider, the "Paste HTML" option makes the transition a little bit easier, though there are a handful of small things you'll have to change. You'll need to wrap your content areas in content block identifier, place a pixel tracker in the html and you'll need to add in a link to your profile center so that subscribers can opt out of email communications if they'd like to. No worries though, there are pre-made code snippets that make this whole process super simple. 

The best tutorial I've found over email templates [is the following video tutorial here](https://www.youtube.com/watch?v=RVvVLvcSBMM), it's well worth the watch.

***

### Email Tracking  

When you're in Email Studio, there should be a "Tracking" tab up on the top tab bar. If you hover over that tab you should see a drop down with a link that says "Sends". Click that "Sends" link so that you can check out the tracking on your email sends. Next you'll want to click an email to take a look at how your consumers interacted with that email. You can view things like unique opens, unique clicks, unsubscribes, delivery rate, forwards, and what links were clicked.  

Emails are only listed as "Delivered" in these tracking reports when they didn't bounce.  

One incredibly important thing here is to make sure that you group send tracking data into folders consistently. If you don't, things can get really unruly really fast. This data is retained forever. You wanna keep someone on top of it.  

The tracking is done via tracking pixels (1x1 transparent GIF images) that are placed in your emails by Marketing Cloud, however there are some interesting things to know about this tracking pixel:  

1) If a user turns off images on your email, it is not counted as being opened, just as being clicked.  
2) If you use HTML Paste when create emails/templates you are prompted to add the tracking pixel code. If you don't, your sends won't be tracked.  

This covers the basics, but there's like so much more you can do with tracking in Email Studio. You can [check out this help doc to read all about it](https://help.salesforce.com/s/articleView?id=sf.mc_es_tracking_overview.htm&type=5).   