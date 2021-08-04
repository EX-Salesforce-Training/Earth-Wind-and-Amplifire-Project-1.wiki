# Set up

For some reason, SFDX is finnicky about creating new queues and apps. So in order to push the metadata to the org, you must create a new lightning app from the App Manager whose app name is "D&D", and whose developer name is "DD". Further, you must create a new queue whose label is "Assignment Arbitrators" and whose queue name is "Assignment_Arbitrators" with Quest as its object. Also, you must update the emails listed for escalation and autoassignment rules to an email registered in your org.

# Quest Page

The left table displays a list of 10 pages at a time, paginated by the standard controller pagination methods. When you click the "show" button in each row, it will display the description and title of the quest in the panel on the right side of the page. It does this by setting the questId variable in the Apex extension class, and by using Javascript to set the description, this is done because the description is a rich text field and needs to be formatted. 

It will also spawn the "Accept" button and the assignee email field. Here you can assign a guild member to this quest via their email. Clicking the "Accept" button submits the quest record for approval to the assignment arbitrators queue. The quest status will be changed to "Open". If the quest is approved, its sub-status will be set to accepted, if rejected, it's status will be reset to "New".

By clicking the "New Quest" button on the left side of the screen, you will be presented with the opportunity to create a new quest via a modal.

# Guild Hall Page
A page to show different components of the D&D app. It displays the Guild hall name, facilities, related parties and all the quests currently in place. 
It is done by using a standard controller for Guild Hall and an extension for query the things needed for the page as well as customizing the pagination to ten. On the page everything is seperated by page blocks for each section for easier readability. It starts on the page for guild hall lists. When the user selects a certain guild hall the name of the guild hall and all related parties, quests, and facilities are then displayed on the guild hall page. It has next and previous command links that display if there are more records to display.
              ---Testing for the GuildExtension Extension class
               Testing was done on the methods within the class. All three methods, getFacilities, getQuest, and getGuildList has bulk testing, single and negative testing. They all passed their individual test.

# Guild Member Page
The Guild Member List page shows all of the guild members in the system as well as information about them. Clicking on one of their names will take you to the page for that user, where more information can be viewed and edited. The list operates mostly out of a standard list controller, and pulls the class filters from the list views in the org. The individual page runs out of a custom controller.

# Reports and Dashboards
 Reports are done to show what levels that a guild member was at when they failed a quest as well as the danger level for the quest. Another report was done on what account or business type was used to create a quest on a particular danger level. The third report was on party quest history, what each party did and the status and sub-status for each quest done. The last one was on guild members quest history and the quest's related status and sub-status. Finally a dashboard was created to host the charts for those reports in a easy to read way, and easy to follow what is going on at a quick glance.

# Sales and Service Cloud
Products were created on Quest handler and Guild Member subscription. That was added to a price book called Price of Subscriptions. An Auto-Response rule was added for cases, to respond to new cases. An Assignment rule was also added to Cases to assign them to handlers. Then an escalation rule was added for Cases, if it has not been dealt with in 48 hours it gets escalated to a queue. Campaigns were created for tracking the sales of subscriptions, two different campaign hierarchies. One was on ad banner campaigns with the highest being the longest, the next one with more of a budget and the last having a short timeframe. The other campaign was on telemarketing, the highest with the most time and the lowest being six months.
