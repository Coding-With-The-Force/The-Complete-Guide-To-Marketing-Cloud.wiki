### Licensing Requirements  

The following are required to be able to use the Google Analytics 360 integration in Marketing Cloud:

1) Access/licenses to use Journey Builder within Marketing Cloud.  
2) License's for Google Analytics 360 Integration within Marketing Cloud.  
3) License's for Google Analytics 360 via the [Google Marketing Platform](https://marketingplatform.google.com/about/?visit_id=637997993217098237-3937765668&rd=1). **THIS WILL ALSO WORK WITH THE FREE LICENSE VERSION OF GOOGLE ANALYTICS!**  

***

### Google Analytics 360 Integrations 6 Core Features  

1) **Simplified Setup** - Setup can (theoretically) be done in 3 simple steps: Authenticate Marketing Cloud using Analytics 360 credentials,
Set your UTM tagging structure (one time only), Apply to any journey with one click.  

2) **Cross-Channel Analytics** - View your Analytics 360 reports (Site Usage, Ecommerce, and Goals) in one Marketing Cloud dashboard.  

3) **Content Performance** - Go beyond open rate and click rate and learn what content resonates (or doesn’t) with your customers. This is accessed in the same Journey Analytics dashboard as the rest of your customer engagement metrics.  

4) **Website Optimization** - Augment the audiences you create in Analytics 360 with Marketing Cloud engagement data, collected through the UTM parameters appended to your email links, to enhance your web optimization tests and personalize the site experience based on a wider, cross-channel view of your consumer.  

5) **Marketing Attribution** - Enrich the attribution reports in Analytics 360 with Marketing Cloud engagement data, collected through the UTM parameters appended to your email links, to give you a more complete and accurate view of which channels and tactics lead to the best results.  

6) **Audience Activation** - Create audiences in Analytics 360 based off of users’ rich web and app browsing behavior, then share and activate them directly through additional Marketing Cloud channels like email, SMS, or push notifications.  

***

### How to Setup GA 360 in MC

**Prep Work**  

Make sure to do the following prior to attempting to trying to access or setup anything within Marketing Cloud for Google Analytics 360:    

1) Make sure that your user has admin access to both Marketing Cloud and the Analytics 360 account and property. More permissions info [here](https://help.salesforce.com/s/articleView?id=sf.mc_gai_configure_user_permission.htm&type=5)  

2) Make sure you've actually setup Google Analytics on your site you'd like to capture analytics for by following the instructions [here](https://support.google.com/analytics/answer/1008080?hl=en#zippy=%2Cin-this-article)  

3) If you want to measure conversion and/or commerce info make sure to enable and setup ecommerce tracking via your Google Analytics 360 account and setup your site with it. More info [here](https://support.google.com/analytics/answer/1009612#zippy=%2Cin-this-article).  

**Link GA 360 to MC**  

Follow the steps outlined in [this guide](https://help.salesforce.com/s/articleView?id=sf.mc_gai_link_to_google360.htm&type=5) to link GA 360 to MC  

**Define Data Access**  

Below is some terminology that's important to understand prior to defining data access for Google Analytics within MC:

1) _**Accounts**_ represent the Analytics 360 product license for a company and access to the app.  
2) _**Properties**_ are the data source(s) for an account (for example, website, mobile app).  
3) _**Views**_ are the filtered or unfiltered reports based on property data (for example, all traffic to Salesforce.com; all traffic to Salesforce.com/marketingcloud).  

With those terms in mind, you can now follow the instructions [outlined here](https://help.salesforce.com/s/articleView?id=sf.mc_gai_configure_accnt_prop_views.htm&type=5) to define your data access for GA in MC.  

**Setup Your Measurement Strategy**  

You'll want to measure the effectiveness of your journeys/campaigns, to do so we can setup tracking/measurement parameters! To set those tracking UTM (Urchin Tracking Module) parameters in MC, you can follow the instructions [outlined here](https://help.salesforce.com/s/articleView?id=sf.mc_gai_configure_parameters.htm&type=5).  

**Enable Tracking on your Journeys**  

Now that everything is setup, you just need to enable tracking on your journeys in MC. To do so, follow these steps:  

1) Navigate to the journey you want to track in Journey Builder.  
2) Go to the journey settings for that journey by clicking the settings icon.  
3) To enable tracking for the journey, select the checkbox to Track links for all emails in this journey.  

And that's it, everything is now setup and you're done!

***

### Enable GA 360 Audiences as Data Sources in Marketing Cloud  

Once you have done the setup steps listed above this section, you can now setup audiences in Marketing Cloud so that you can take actionable steps with your customers based on their interactions with you site. Maybe you want to send follow up emails to consumers that left items in their carts? Maybe ask someone who ordered something to make sure they filled out a review? By setting up audiences you can take these actions in your MC Journeys.  

To setup audiences, make sure to follow all of the steps outlined in [this trailhead](https://trailhead.salesforce.com/content/learn/modules/google-analytics-360-integration-for-marketing-cloud/set-up-analytics-360-audience-activation?trail_id=measure-your-marketing-impact&trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator).  

To use Audiences with Journey Builder in your Business Units, follow the [this trailhead](https://trailhead.salesforce.com/content/learn/modules/google-analytics-360-integration-for-marketing-cloud/explore-analytics-360-audience-activation?trail_id=measure-your-marketing-impact&trailmix_creator_id=kristinabereza&trailmix_slug=marketing-cloud-administrator) after you've done the one above!