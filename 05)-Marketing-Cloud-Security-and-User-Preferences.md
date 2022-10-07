### Marketing Cloud Security

***

### Marketing Cloud Security Best Practices

When setting up your Marketing Cloud instance, you can setup some basic security policies by going to **setup -> security settings**. The following are the suggested settings for security:

1) Session Timeout | 20 minutes  
2) Login Expires After Inactivity | 90 days or less  
3) Invalid Logins Before Lockout | 3  
4) Count Invalid Logins Across Sessions | Yes  
5) Minimum Username Length | 8 characters  
6) Minimum Password Length | 8 characters or more  
7) Enforce Password History | 8 passwords remembered  
8) User Passwords Expire In | 90 days  
9) Send Password Change Confirmation Email | Enable  
10) Enable Audit Logging Data Collection | Enable  

Additionally, _**you should NEVER**_ store information like Social Security, passport, driver's license, or other identification numbers issued by governments,
Credit card, debit card, bank account, or other financial account numbers. Marketing Cloud was not built to store this data, nor will it ever be necessary to send in a marketing focused email. DO NOT PULL THAT DATA INTO MC! 

[You can check out the SF MC Security Suggestions in more detail here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_security_settings.htm&type=5) 

***

### Roles
 
**What are Roles?**

Roles in marketing cloud control all the permissions a user has in the system (similar to profiles or perm sets in core SF). **There are three things a role controls access to: objects, actions on those objects and the application in which the actions are allowed in.** An example permission is the following:  

Object: Data Extension   
Action: Deletion  
Application: Email Studio  

For more information on Roles in Marketing Cloud [check out the help docs here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_roles.htm&type=5).  
 
***

**Role Access Checkboxes**

When you give users access to things via roles, you will see the following checkboxes:

**Allow:** The user can see and take action on that permission (like delete a data extension).  
**Deny:** The user does not have permission to see a button or do an action (like deletion).  

If a checkbox is not specified the user may see the button, but no action can be taken. So basically it's like checking Deny, but the user will often still see an action as available when it isn't.    

Unlike core SF, _**in Marketing Cloud an explicitly denied permission always overrides all other permissions**_. When a permission is not explicitly granted or denied, Marketing Cloud defaults to a deny permission unless another role grants that permission.

***

**Role Assignments**  

A role can be assigned to an individual user by business unit, or to an entire business unit (and every user in that business unit inherits the role).  

A user can be assigned multiple roles, unlike core SF you can assign as you need/want to.  

For more info on how to assign roles, check out [the help docs here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_roles_assign_a_role_users_screen.htm&type=5)

***  

### SSO Authentication

If you would like to use SSO to authenticate your users into Marketing Cloud (like via Okta or Ping Identity) you can do so. You can setup a different SSO for each tenant (business unit) or you can set one up for all business units to use.  

More instructions on how to set this up [in the help docs here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_single_sign_on_authentication_via_saml_2.htm&type=5).

*** 

### User Preferences  

Every user can adjust their individual Marketing Cloud preferences, to do so you just need to click your username in the top right corner of the screen and click the "Cloud Preference" link in the drop down list that appears under your username. Once you are redirected, make sure that the "User Settings" tab at the top left is selected. This area will allow users to edit their display name, replay email address, time zone, culture code, etc.  

In "Cloud Preference" area there is also a "Default Login Preference" tab at the top of the screen. If you would like to change the default app that marketing cloud loads for you on login, you can do so here.  

***

### Audit Trail and Advanced Audit Trail  

The Audit Trail product/feature in Marketing Cloud allows admins to track user actions. There are two version of Audit trail, basic and advanced, you can see the differences below:

Basic Audit Trail Can Track the Following Info for up to 30 days (Also available in the Advanced Version):  
1) User Authentication  
2) IP Addresses  
3) Changes to users, roles, and user permissions  
4) Changes to Security Settings, such as logins, password changes and logouts  

Advanced Audit Trail Can Additionally track the below info for 30 days:  
1) Changes to user agents  
2) Session Ids changes 
3) Business unit changes  
4) Changes to content and data for Email Studio, CloudPages, MobilePush, and MobileConnect   

All of this data is made available to you via Automation Studio.

For more in depth information about the two versions of audit trail [check out the help doc articles here](https://help.salesforce.com/s/articleView?language=en_US&id=mc_overview_audit_trail.htm&type=5).   

***

### Data at Rest Encryption  

Data at Rest in encryption can protect your data from being stolen. If someone somehow stole the drive your data was sitting on, they would have no way of reading the data unless they had the key to decrypt that data. So malicious third parties will have a difficult time taking your data even if it's right in their hands. Below are a handful of important facts about this features:  

1) It uses AES256 encryption  
2) It is a paid feature you have to get an account rep to enable  
3) It does not work for Predictive Intelligence, Audience Builder or Social Studio  
4) It does not provide encryption in transit capabilities  

[You can read more about this feature here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_data_encryption.htm&type=5&language=en_US)  

***

### Marketing Cloud Shield  

This product is really just a bundling of two products, Data at Rest Encryption and the Advanced Audit Trail product. The encryption works the exact same as the Data at Rest Encryption product (outlined in the section above) and the Advanced Audit Trail works exactly the same as well (also outlined above).  

If you wanna read more about Marketing Cloud Shield, you do so by visiting [this help doc article](https://help.salesforce.com/s/articleView?id=sf.mc_overview_mc_shield.htm&type=5&language=en_US).  

***  

### Generating Encryption Keys (for SSO, JWT values, and more)  

To create keys to encrypt your data, you'll go to Setup -> Data Management -> Key Management. There you will be able to select the encryption type you'd like to use and setup your keys to encrypt and decrypt your data.

Here are some common examples of when you will want to use encryption keys in MC:  
1) For SSO (Okta, Ping Identity, etc) you'll want to setup an SSO Metadata key.   
2) To encrypts JWT's in custom activites created for Journey Builder you will use Salt keys. This will keep your integration/connection a bit more secure.   
3) You can specify an encryption key to use when sending a file via FTP. To protect it in transit.  
4) You can encrypt and decrypt data in transit using AMPscript when sending data. An example is below.  

AMPscript Key Usage Example:  

```
%%[
     SET @encData=EncryptSymmetric("ExampleData", "AES", "passwordExternalKey", @null, "saltExternalKey", @null, "IVExternalKey", @null)
     SET @clearData=DecryptSymmetric(@encData, "AES", "passwordExternalKey", @null, "saltExternalKey", @null, "IVExternalKey", @null)
]%%
```   

For more info on creating encryption keys [check out the help doc here](https://help.salesforce.com/s/articleView?id=sf.mc_overview_create_a_key.htm&type=5)  
To learn more about encrypting data during file transfers [check out this help doc](https://help.salesforce.com/s/articleView?id=sf.mc_overview_use_a_created_key_with_file_transfer_activities.htm&type=5)  
If you would like to encode your custom activities [check out these dev docs](https://developer.salesforce.com/docs/marketing/marketing-cloud/guide/encode-custom-activities-using-jwt.html)  
Wanna find out how to setup keys for SSO? [These docs have you covered](https://help.salesforce.com/s/articleView?id=sf.mc_overview_single_sign_on_authentication_via_saml_2.htm&type=5)  

***  

### SSL Certs  

For all of your CloudPages, Email Tracking Links, Email View as a Web Page, and Portfolio and Content Builder content you will want/need SSL Certs in Marketing Cloud. Otherwise your customers will likely be presented with an "untrusted site" screen in their web browser when viewing your Marketing Cloud content (You can also get them for Legacy Landing Pages but almost no one is gonna have those).  

You will want a total of 4 certs, one for each of the areas listed above and they can be acquired either via Marketing Cloud which requires zero work on your end (albeit for a substantial price hike as compared to normal SSL Cert rates), or you can obtain them on your own either by generating them for free using [OpenSSL](https://www.openssl.org/) or by using a 3rd party certificate authority.  

You can read more about when to use SSL Certs and your available options [here](https://help.salesforce.com/s/articleView?id=sf.mc_es_ssl_certificates.htm&type=5)  
