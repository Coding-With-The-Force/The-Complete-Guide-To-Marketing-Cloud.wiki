### Marketing Cloud Tenant Types  

A tenant is your top-level Enterprise account and its business units, your Core account, your top-level Agency account, or your Client account, depending on your tenant type.  

Based on the edition of marketing cloud that you purchased (Basic, Pro, Corporate or Enterprise) you will have a specific type of tenant. Below is the list of tenant types in MC:  

1) Enterprise 2.0 - A tenant is the top-level account and includes all associated business units.  
2) Enterprise 1.0 - A tenant is the top-level account and includes all associated On-Your-Behalf or Lock & Publish business units.  
3) Core - A tenant is a single account.  
4) Agency - Each top-level account and each associated client account is a separate tenant.  

[More info on tenant types here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_tenant_types.htm&type=5) 

***

### Account, Business Units and MID'S (Member Identification Code) 

When your Marketing Cloud org is provisioned you will choose/setup an account name (done by SF). This account becomes your top level enterprise account and is assigned an MID.  

Additionally, all business units created in your Marketing Cloud account will have an MID associated with them as well.  

To find out your MID (which you may need to find your tenants server status or to just find your instance URL on trust.salesforce.com), go to Setup -> Account Settings and you'll find the MID and account name listed there.   

***

### Marketing Cloud Instance Info and Allowlisting IPs 

When doing integration work, figuring out what IP's to allowlist, as well as other things, you will likely need to know what instance your Marketing Cloud org sits on. The only way to get this information currently is to go to [status.salesforce.com](status.salesforce.com) and find your Marketing Cloud instance by entering in your MID into the search bar.  

For more information on everything related to allowlisting marketing cloud [check out this help doc article](https://help.salesforce.com/s/articleView?id=sf.mc_es_ip_addresses_for_inclusion.htm&type=5)    

***

### Setup Account Basics/Company Info

Navigate to Setup -> Company Settings -> Account Settings once here you can update/input your company information (name, address, default timezone, etc).  

Here you can also setup your default reply email address as well as your default email address display name. Be careful what you place here as it will become accessible to everyone.

You can also setup default headers and footers for your emails here.

***

### Alert Manager  

To make sure you are alerted whenever a journey or script breaks among many other things, make sure to go to the alert manager and setup an inbox to receive alerts when things fail. You can set this up by going to Setup -> Company Settings -> Alert Manager and selecting an email address to send the alerts to.  

***

### Marketing Cloud Navigation

**Calendar Link** - This link at the top left of the page links to a calendar of all your past and future email sends. 

**Campaigns Link** - This link at the top left of the page links to a page where you create campaign tags that you can assign to a variety of assets and emails to help organize and track specific communications. 

**App Radio Button Toggle** - This toggle under your username in MC allows you to see all apps available in MC or just the apps you actually have purchased and have access to. 

**Cloud Preferences** - This button in the drop down list under your username allows you to customize your personal user settings like your timezone, which page you'd like to view first upon logging in and more

***  

