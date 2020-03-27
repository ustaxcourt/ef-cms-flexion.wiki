# Document QC

* Docket 
  * Inbox - oldest to newest by Received date
  * In Progress  - oldest to newest by Filed date 
  * Processed  - newest to oldest by Filed date

## QC Icons 

### Docket
* If Unread - Bold with closed envelope icon
* If High Priority - Red exclamation point (could be shown in Inbox or Processed tab) (not implemented yet)
* If High Priority and Unread - Red exclamation point and bold (not implemented yet)
* If Unassigned - Yellow question mark 

## Unread items 
* Unread document QC items are indicated by bold text (Document title) and a closed envelope icon 
* Total number of unread items is displayed next to the My Document QC page title
* Documents are considered “read” when the user clicks on the item into the Document Detail page from their Document QC inbox  
* Section Document QC inbox does not indicate unread messages 
* Message count shown on Section QC should be number of TOTAL messages in box

* A document that has not been QC'd line will be bold and there will be a red star icon next to the docket record on the docket page

## High Priority QC Items 
* High priority document QC items are indicated with a red exclamation icon and sorted at the top of the inbox 
* Any document filed in a case that is calendared for trial, hearing, pretrial conference or oral status reports should automatically be tagged as high-priority. The high-priority items should be further prioritized by trial/hearing date. Closest trial/hearing date first then second closest etc.


## QC Flow for Docket 
* All new external filings after the Petition is served to IRS appear in the Docket Section Document QC as unassigned
* Document gets assigned to clerk, shows up in clerk’s Inbox and in Section Inbox as assigned to clerk
* If Clerk performs QC action but does not complete/save, document is moved to In progress tab
* Clerk performs QC action and completes, document is moved to Processed tab (Document can stay in Processed tab for 7 days)
* Clerk can complete and send message to another user.
* Docket clerk can complete document QC and come back to make edits as needed later.
* On view of document after QC is completed users will be able to see who completed the QC and when it was preformed on the document detail page.
* Clerk may sign the pdf
* while QCing a document, if document name, COS, Filed vs Lodged are changed, and/or add additional information 1 is added a notice of docket change is added to the docket record and a new coversheet is created to go on top of the old coversheet on the updated document.
* Once a Document has been Qc’d the docket clerk’s name and date the document was QC’d will display on the document info page.
* While QCing a page the docket clerk’s name can check a checkbox on the document info page to add to the pending report (if it is not motions, Order to Show Cause, Proposed Stipulated Decision, which are automatically tracked)

## Docket Section Document QC - View for Other Court Users  
* Docket Section Document QC inbox is visible to all court users except the Petitions Section. Court users outside of the Docket section see a variation of the Docket Document QC inbox 

# Add Docket Entries - External Paper Filings 
* See [Add Docket Entry - Externally Filed Paper Documents User Flow ](https://www.lucidchart.com/invitations/accept/274f4958-92c5-4d5f-9e20-b75ef92ba74a)
* Document type select component - user can enter in the event code or document title; matching event codes should be listed first in results 


# Edit Docket Entries - (Docket Clerk Only)
* A docket clerk has the ability to update the docket record with/without adding a change of docket entry addition
* Edit links appear at the far right of the docket record table for each QC completed document
* When the Docket clerk clicks on the edit link on a document the document entry edit page displays with 3 tabs document info, service and actions.
* If document name, COS, Filed vs Lodged are changed, and/or add additional information 1 is added a notice of docket change is added to the docket record and a new coversheet is created to go on top of the old coversheet on the updated document. 
* When other changes are made no change of docket record is issued but original coversheet is updated as needed.
 