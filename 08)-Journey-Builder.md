### What is a Journey?

A customer journey is a series of steps a customer goes through during a touchpoint with a company. Touchpoints can include: clicking an ad, reading an email, making a purchase, returning an item in the store, talking to a service agent on the phone, downloading a whitepaper, or redeeming a coupon. Journeys are the building blocks of the individual customer experience.

***

### The Four Pillars of a Perfect Journey  

**Set a Goal** - Before you setup a journey you first need to create a high level specific goal that you intend for that journey to accomplish; something like increase the number of purchases for a specific type of item. These goals drive the design of your journeys.  

**Define your Audience** - The next thing you need to know is the audience that your journey hopes to interact with. You need to define your customer lifecycle to help determine who would be the best audience in any given situation (lifecycle example: acquire -> onboard -> engage -> retain -> advocate). Once you have that lifecycle down you can determine key moments in that lifecycle like moments where a customer may want to know something to make a decision or a moment where a customer might want to buy something but could use just a bit more info; and you can use your journey to engage them in those critical moments.  

**Identify and Collect Data Needs** - You need to figure out what data you need from/about your customer to help personalize their journey. Start simple, with name and email and create goals for what additional data you might want/need to make even better journeys and work towards that.  

**Craft your Content and Channels** - Now that you have all of the above figured out you need to figure out what channels (email, sms, push notifications, etc) your would like to contact your consumer on in the journey and craft the content for those channels.  

**Map Your Journey** - Now that you have all the information from the four areas above, you can map/diagram out your journey, make sure it looks good to go and then build it out in journey builder!

This [Customer Journey Worksheet](https://a.sfdcstatic.com/content/dam/www/ocms/assets/pdf/datasheets/mc-customer-journey-worksheet-set.pdf) can really help the brainstorm/mapping process for the above steps!

***

### Journey Builder Basics

To get to Journey Builder, click the Journey Builder link in the top nav bar. If it's not available, you likely don't have permissions to access it or it has not been provisioned for your marketing cloud instance. Once you click the link you'll be presented with the journey builder dashboard, which has the following seven items in it:  

1) **Journey Folders (left side of the dashboard)**: Store journeys in folders so they’re easy to find. You can organize your journeys immediately after creating and saving them, or you can add journeys to folders from the Journey Builder dashboard at any time.  
2) **List of Journey**: View a list of all journeys or the journeys available within each folder. This list includes status, performance, and when the journey was last modified.  
3) **Journey Search Bar**: Looks at journey titles and descriptions to help you find specific journeys.  
4) **Create New Journey Button**: This is your starting point to create a new journey from scratch or a template.  
5) **Entry Sources Top Tab Bar Item**: View the entry sources previously used for your journeys. Entry sources can be unique or shared among journeys. From here, you can also test, copy, or delete entry sources.  
6) **Journey History Top Tab Bar Item**: Use the ContactID to view a contact’s path through a journey or journey version.  
7) **Journey Templates Top Tab Bar Item**: Contains predefined, editable journeys that show in-context guidance based on common use cases and marketing best practices. Get a head start creating your journey with Journey Templates.  

If you create a new journey or click on an existing journey to edit it, you'll be presented with the Journey Builder Canvas. The Journey Builder Canvas has 4 distinct areas:

1) **Journey Title**: The first thing you notice is the title and a description of the journey you’re viewing. If you are creating a new journey, add a title and description here. You will also see which version of the journey you’re viewing. If there is more than one version, you can click to see other versions.

2) **Entry Sources and Activities**:  
     * Entry Source: This tells Journey Builder the data source for a particular journey. Entry sources include Data Extensions, API events, 
       audiences, CloudPages, Salesforce data, or events. All journeys must begin with an entry source.

     * Canvas Activities: These are available message actions, decision points, updates, or a combination of these elements that guide the 
       customer journey until the customer reaches a goal or the endpoint of the journey.  

     * Flow Control Activities: Flow control activities are how you manage your contact’s experience through the journey.  

     * Customer Updates: This activity prompts the Marketing Cloud system to update a contact’s information in a data extension.  

     * Sales & Service Cloud Activities: Use these activities to interact with Salesforce Sales & Service Cloud within Journey Builder. These 
       activities are only available in accounts that have the Marketing Cloud Connector installed.  

3) **Journey Canvas**: The Journey Canvas is where you drag and drop canvas activities to build the customer journey

4) **Journey Builder Toolbar**: The toolbar shows the status of the journey you’re viewing. This is also where you manage the journey you’ve created.

***

### Entry Sources

Every Journey must have one (and only one) entry source selected from it. These entry sources are what feed the relevant consumer/contact data into the journey. The two most common types of Entry Sources are Data Extensions or Events.

**Data Extensions** - A data extension entry source in Journey Builder takes an existing data extension from Email Studio or Contact Builder, or a List from MobileConnect, and places customers into the journey according to a schedule. If your data is stored in multiple data extensions, you can create a single data extension using a query. Queries can be created in Automation Studio using the [SQL Query Activity](http://help.marketingcloud.com/en/documentation/automation_studio/using_automation_studio_activities/using_the_query_activity/).   

**Events** - An entry event requires some change in customer data that triggers an evaluation of that contact for inclusion in the journey. These events can be anything from API events to changes in your data in Sales or Service cloud. 

***

### Custom Activities  

Journey Builder has a ton of out of the box activities that can cover most scenarios ([you can read about all of them more here](https://help.salesforce.com/s/articleView?id=sf.mc_jb_canvas_activities.htm&type=5)), however, there are some scenarios when you may want activities to occur on a proprietary system (an internal db) or just somewhere not supported by out of the box activities. In these cases, custom activities will need to be built.  

To build a custom activity you need to be knowledgeable in the following areas:  

1) [RequireJS](https://requirejs.org/) (a JavaScript module and file loader)  
2) [jQuery](https://jquery.com/)  
3) [PostMonger](https://developer.salesforce.com/docs/marketing/marketing-cloud/guide/using-postmonger.html) (a JS events framework)  

Once you have a decent understanding of those libraries and how they function you can use the following guide to build out your custom activity: [Custom Activities Developer Guide](https://developer.salesforce.com/docs/marketing/marketing-cloud/guide/creating-activities.html)  

There's also a GitHub repo with a decent example [located here](https://github.com/salesforce-marketingcloud/sfmc-example-jb-custom-activity)  

Additionally a helpful SF Dev video walking you through the process exists here: [Custom Activities Dev Walkthrough Video](https://youtu.be/Naa31iOZFlI)   

Good debugging tips exist in [this trailhead](https://trailhead.salesforce.com/content/learn/modules/custom-activities-in-journey-builder/troubleshoot-your-custom-activity?trail_id=manage-campaigns-with-journey-builder&trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator) if you're having issues with your custom activity after building it and installing it as a package in your MC org.  

It goes without saying, but always make sure to heavily test your custom activity prior to utilizing it with customers in a journey.  

***

### Journey Templates  

Lots of Journey's are very similar in nature, but just have small tweaks you may want to make with them. Using Journey Templates can make things quite a bit easier when setting up a brand new journey. To learn how to use or setup a journey template, check out [this help doc link](https://help.salesforce.com/s/articleView?id=sf.mc_jb_journey_templates.htm&type=5).  

The default Salesforce built Journey Templates are listed below:  

* Abandoned Cart - Everyday Purchase  
* Abandoned Cart - Significant Purchase  
* Anniversary Send  
* Birthday Journey with Coupon  
* Event Follow-up  
* Welcome Journey  
* Welcome Journey with Engagement  
* Behavioral Targeting with Audience Studio  
* Re-engagement  

***

### Single Send Journeys   

Sometimes you only need to send a single message to your customer that requires no follow-up. This is where Single Send Journeys come in to play. 

To find out more about single send journey's, check out the links below:  
1) [What are single send journeys](https://help.salesforce.com/s/articleView?id=sf.mc_jb_manage_single_send.htm&type=5)  
2) [How to create a single send Journey](https://help.salesforce.com/s/articleView?id=sf.mc_jb_create_single_send_journey.htm&type=5)

***

### Multi-Step Journey - Welcome Campaigns

When you have a new customer you often have a lot to say, so much so in fact that it's not in your best interest to send it all in a single email. Instead you can you a multi-step journey to create a welcome campaign! You can ready more about welcome campaigns, why they are useful and how to set them up [here](https://help.salesforce.com/s/articleView?id=sf.mc_jb_welcome_campaigns.htm&type=5).  

***

### Validating your Journey's  

To make sure that all of the configuration for your Journey is correct and isn't missing anything, you should run the validation tool to ensure nothing will break when your journey is activated (this is actually run, no matter what when you attempt to activate a journey, but you can manually run it to). To find out more about the journey validation tool [check out the help doc articles here](https://help.salesforce.com/s/articleView?id=sf.mc_jb_validate_your_journey.htm&type=5).  

***

### Testing your Journey's  

Testing your Journey's after you've set them up is extremely important so that you can ensure that the right things will be sent out to the right people. This is different from Journey validations, which is done automatically upon the activation of your journey. To find out more about how to test your journey's in Marketing Cloud, [check out the help doc articles here](https://help.salesforce.com/s/articleView?id=sf.mc_jb_journey_testing.htm&type=5)

***

### Creating new Versions of a Journey

You may decide after using your journey for awhile that you'd like to update it, maybe you want some more decision splits or to update the filters on your entry source. To do so you can create a new version of your journey, [which you can read about more here](https://help.salesforce.com/s/articleView?id=sf.mc_jb_journey_versions.htm&type=5). However there are a few things you should take note of when creating new journey versions:  

1) Only one version can be active at a time. A journey version is a draft until it is activated. Only one journey version can be active at a time, and only an active journey can receive new contacts through the entry source. Once a version is active, you cannot modify or edit entry sources or activities on the canvas. To make changes, create another version.  

2) Contacts that exited a previous version of the new journey can move to a new version. Contacts moving through the previous version of the journey don't automatically move to the new version. The previous version remains active until all contacts exit that version.  

3) Don’t stop a running journey. You can create drafts from an inactive or stopped journey, but inactive or stopped journeys cannot be restarted or relaunched. A stopped journey immediately halts the activities and ejects all the contacts in the journey.  

***

### Path Optimizer  

Path optimizer is a tool you can use inside Journey builder to test up to 10 different varieties of message sends to consumers (unlike [A/B Testing](https://help.salesforce.com/s/articleView?id=sf.mc_es_ab_testing.htm&type=5) which can only test 2 varieties). Also, at the end of a specified period of time it will give you statistics to prove which path was most successful! To read more about how to setup path optimizer in a journey builder journey [check out the following help doc](https://help.salesforce.com/s/articleView?id=sf.mc_jb_path_optimizer_test_activity.htm&type=5).  

[A good trailhead describing how to set this up is here](https://trailhead.salesforce.com/content/learn/modules/path-optimizer-in-journey-builder/create-a-path-optimizer-activity?trail_id=manage-campaigns-with-journey-builder&trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator).   

*** 

### Einstein Send Time Optimizer  

* You must have Marketing Cloud Einstein for Corporate, Enterprise, or Pro edition accounts to use this feature 

Have you ever wondered what exact day and time would lead to the highest open rate for each individual contact? Einstein Send Time Optimizer uses machine learning to aggregate data about your contacts and make the best guess as to when that time would be. You can use it in your journeys by just dragging and dropping the node immediately before a message send node on the canvas. [More info on how to use this feature here](https://help.salesforce.com/s/articleView?id=sf.mc_jb_einstein_sto.htm&type=5)

***

### Reporting on Journeys  

Everybody likes reports, especially on Journeys! You can check out the most relevant information on how to setup reporting for Journeys below:  

1) [Getting Started With Reporting in Marketing Cloud](https://help.salesforce.com/s/articleView?id=sf.mc_re_reports.htm&type=5)  
2) [Creating Standard Reports](https://help.salesforce.com/s/articleView?id=sf.mc_re_create_a_report.htm&type=5)  
3) [Creating Journey Builder Send Summary Reports](https://help.salesforce.com/s/articleView?id=sf.mc_re_journey_builder_email_send_summary_report.htm&type=5)  
4) [Creating Journey Builder Email Sends By Day Reports](https://help.salesforce.com/s/articleView?id=sf.mc_re_journey_builder_email_sends_by_day_report.htm&type=5)  
5) [Viewing Journey History Reports](https://help.salesforce.com/s/articleView?id=sf.mc_jb_journey_history.htm&type=5)  
6) [The Journey Analytics Dashboard](https://help.salesforce.com/s/articleView?id=sf.mc_jb_use_analytics_dashboard.htm&type=5)(only for use with the Google Analytics 360 plugin)  

***

### Organizing Journeys  

You can organize your Journey's in each Business Unit within your marketing cloud instance by using Tags and Folders. Tags help make searching for journeys easier via the search bar, and folders make grouping like journeys together easier, in turn, making journeys easier to find.  

[How to Tag a Journey](https://help.salesforce.com/s/articleView?id=sf.mc_jb_tag_journey.htm&type=5)  
[How to Create and Manage Journey Folders](https://help.salesforce.com/s/articleView?id=sf.mc_jb_organize_your_journeys.htm&type=5)  

***

### How to Practice Creating a Journey without a Marketing Cloud Instance:  

You can practice creating a journey by following along with [this trailhead](https://trailhead.salesforce.com/content/learn/modules/quick-start-create-and-send-a-message-in-journey-builder/define-your-audience-and-message?trail_id=manage-campaigns-with-journey-builder&trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator). It gives you access to the [Marketing Cloud Journey Trailhead Simulator](https://dfc-data-production.s3.amazonaws.com/files/ti/thi/THI-000136/index.html). You can build out your own example Journey with it! 

***

### Other Resources  

[What is Journey Builder?](https://www.salesforce.com/products/marketing-cloud/journey-management/)  
[Journey Mapping Resources/Examples](https://www.salesforce.com/products/marketing-cloud/resources/customer-journey-map-examples/)   
[The most comprehensive Journey Builder Trailhead Trail](https://trailhead.salesforce.com/content/learn/trails/manage-campaigns-with-journey-builder?trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator)