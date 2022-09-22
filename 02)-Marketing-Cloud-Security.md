### Marketing Cloud Security

***

### Marketing Cloud Security Best Practices

[Link to SF MC Security Suggestions](https://help.salesforce.com/s/articleView?id=sf.mc_overview_security_settings.htm&type=5) 

***

### Roles
 
**What are Roles?**

Roles in marketing cloud control all the permissions a user has in the system (similar to profiles or perm sets in core SF). **There are three things a role controls access to: objects, actions on those objects and the application in which the actions are allowed in.** An example permission is the following:  

Object: Data Extension   
Action: Deletion  
Application: Email Studio   

***

**Role Access Checkboxes**

When you give users access to things via roles, you will see the following checkboxes:

**Allow:** The user can see and take action on that permission (like delete a data extension).  
**Deny:** The user does not have permission to see a button or do an action (like deletion).  

If a checkbox is not specified the user may see the button, but no action can be taken. So basically it's like checking Deny, but the user will often still see an action as available when it isn't.  

***

**Role Assignments**  

A role can be assigned to an individual user by business unit or to an entire business unit (and every user in that business unit inherits the role).  

A user can be assigned multiple roles, unlike core SF you can assign as you need/want to. 

*** 

**Additional Documentation**

[MC Roles Help Docs](https://help.salesforce.com/s/articleView?id=sf.mc_overview_roles.htm&type=5)  
[How to Assign Roles in MC](https://help.salesforce.com/s/articleView?id=sf.mc_overview_roles_assign_a_role_users_screen.htm&type=5)