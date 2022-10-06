### Reports in Analytics Studio  

Oh you wanna make reports bruh? No problemo, just hover over the "Analytics Builder" button in the top bar of the Marketing Cloud Dashboard and select the "Reports" option from the drop down list of links.  

![Analytics Builder Link](https://github.com/Coding-With-The-Force/Marketing-Cloud-Admin-Exam-Guide/blob/main/images/AnalyticsBuilder.JPG)  

Once you're there you'll click the "View Catalog" button to view the list of all the reports available to you.   

![View Report Catalog](https://github.com/Coding-With-The-Force/Marketing-Cloud-Admin-Exam-Guide/blob/main/images/CreateReport.JPG) 

Once you've found a report you'd like to create from the Catalog of reports, click the create button next to it. You'll then be able to setup everything for your report. Once you've setup your report you can email, FTP, download or snapshot the report, you can also schedule your report to be run automatically by clicking the calendar icon at the top right of the report.  

Below are a handful of reporting tips:  

1) When you set a custom date range, the system generates a report based on data as it appears at 12:00 AM on that date. To include data from the end date, set the end date parameter to the following day. For example, if you want to include data from May 1 through the end of the day on May 17, set May 18 as the end date.  
2) It's recommended to use shorter data ranges for reporting parameters. If you select 6 months or a year, it can take a long time to run the report, depending on how much data is in the account. The report stops running if it’s active for more than 3 hours.  
3) Where noted, some reports are not available to view as a web page and require you to select a format for file export.  
4) Larger reports that you can’t view as a web page must be delivered by email or sent to FTP.  
5) Reporting capabilities are only available on standard data extensions that are a core part of the Marketing Cloud. Reports for any customer created data extension are considered custom. 

_**If you want to create custom reports**_ (as mentioned in bullet point 5 above), you need to now use what is referred to as Marketing Cloud Intelligence. However, when googling you may still find references to its previous name "Datorama" or its predecessor "Marketing Cloud Discover". Datorama was rebranded very recently as Marketing Cloud Intelligence and Marketing Cloud Discover was decommissioned in April 2022. 

For considerably more in depth information about the reporting capabilities of Marketing Cloud, [check out the help docs here](https://help.salesforce.com/s/articleView?id=sf.mc_re_standard_reports.htm&type=5).  