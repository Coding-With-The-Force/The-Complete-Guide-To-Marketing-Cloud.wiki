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

