# **Below are some of the basic needs we have for us to kick start using ERPNext at earliest :** 
* Clean Interface & Important markers like Color Shades etc for pointing out point of action in TODO's and Issues, and also gather TODO's for each case together.
* Pop up for call notification & Integration. Current system we have is Exotel Integrated to Vtiger. You can see what is built currently here. Also Exotel API are here
* Sms Integration in workflows based on Issue or TODO assignment. We are currently using SMS99 services, but we would try to shift to TextLocal or some other services.
* Import of Data from Vtiger to ERPNext.
  * I have attached a dump file of 946 cases and all details, which you can refer to for now. I will try to work on a better export data set. 
  * I have also given access to unmesh@mntechnique.com email id for Vtiger, so that he can have a look of the whole system what we are currently using.

**A few more things we need to work as soon as basic version is out are below :**

* Login via Mobile number and not email (As per our discussion we understand that there is a an issue in Git for this and should be on the floor in near future)
* SLA's for TODO's or Issues, to make sure priority cases if not done in time are escalated and followed up.

**Some other additional things & valuable suggestions which came up in our discussions are as below : **

* Farmers could be modeled as Leads instead of Customers, as Lead go well with the CRM module and on longer run is a better way, and the existing Integration build between ERPNext & Knowlarity is also based on this. Would like to see if you have an existing working demo of ERPNext & knowlarity, so that we can gather more clarity
* The Government officials who would be supporting the issue resolution could be modeled as Employees and we can use the HR Module to maintain hierarchy(escalation), department wise categorization etc, and they can be connected to user module and can be given access to tickets.
* KisanMitra Helpline also would want to work towards making this data in Public Domain, both to make the System Accountable and Transparent, but also to build pressure on Local officers for quick resolution. For such a thing, what data should a public user access, and what they shouldn't has to be worked on.
* Encryption of key fields becomes necessary, and hence we would need to work towards it. 
* Webuser type could be used to give permissions and access to Common Public.
* We also discussed on the FPO requirement, and we understood that the modification to make Farmer to do all three actions Sell, Buy , Take Credit,  etc would require to change core functionality. There was a reflection that if this could be done within the Agriculture Module itself. Sudheer who is also marked in the Email is on leave, and he has been in discussion with Rushabh on this too, but you could also involve and suggest how we can take this up, as this a key priority for CSA-FPO development to go ahead.

**Another few things which we could take note post discussion here at CSA are below : **

* Currently we are documenting in major all the issues in Text format. Though we had a detailed 4-5 page questionnaire based on Issue type earlier when we started, our Counsellors & Team eventually shifted to documenting the cases in just sentence format. This lead to poor gathering of data, leading to inability of us to analyse it well. Another issue is also about readability, as our Counsellors come from Non-English background, their English is also not consistent. Hence we are planning to address it by streamlining by making the fields more structured and intuitive to enter. But we would also need to have some way of auto summarising the issue to send mail/sms based on few selected fields of data. Something like a concatenate function in Excel, so that it could be easily printed out too. As majority of the Reviews are done in Print format currently. Also Local Language(telugu) is something I have been looking into, and this would help that effort too.
* Also grouping & Sub-grouping of Fields in Doc Types for taking down various types of Issues is of paramount importance, as it decides the flow of the call, gathering of important facts as well as makes the issue more readable. We have spend loads of time on this on understanding it in various systems, would be great if your team could also pitch in sometime here. 
* Dashboard and Reports I think is fairly great in Frappe/ERPNext , hence didn't raise it, but we would be focusing on using it too.