# Set up

For some reason, SFDX is finnicky about creating new queues and apps. So in order to push the metadata to the org, you must create a new lightning app from the App Manager whose app name is "D&D", and whose developer name is "DD". Further, you must create a new queue whose label is "Assignment Arbitrators" and whose queue name is "Assignment_Arbitrators" with Quest as its object. 

# Quest Page

The left table displays a list of 10 pages at a time, paginated by the standard controller pagination methods. When you click the "show" button in each row, it will display the description and title of the quest in the panel on the right side of the page. It does this by setting the questId variable in the Apex extension class, and by using Javascript to set the description, this is done because the description is a rich text field and needs to be formatted. 

It will also spawn the "Accept" button. Clicking the "Accept" button submits the quest record for approval to the assignment arbitrators queue. If accepted, the quest Status changes to "Open", its Sub-Status changes to "Accepted", and...