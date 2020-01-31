# Access
* Public-facing pages will be optimized for smaller screens and be fully accessible (tested with screenreaders, keyboard navigation, etc)
* Internal Court pages will not be tested on smaller screens as their access is limited to laptops or desktops and will only be minimally tested for full accessibility (de-prioritized due to shortened timeframe for MVP)
* Internal Court pages will be optimized only for Google Chrome, as internal users will be told to access it this way (to eliminate timely cross-browser testing for MVP) 

# Messages 
* Inbox - oldest to newest - Filed date 
* Sent - newest to oldest by Sent Date

## Message Flow 
* Message comes into Individual and Section Inbox and always displays the message text
* When clerk forward a message (sent to), the message moves to Sent tab for both Individual and Section
* When clerk completes, the message, it is not visible in the Sent tab, but will display on the Document Detail > Completed Messages 
* Open messages appear in In Progress Messages on case detail page
* All messages for a document appear in Document detail page in either In Progress or Complete tabs 

## Unread messages
* When a new message is received, a closed envelope icon is displayed next to the Messages link in the header 
* Total number of unread messages is displayed next to the My Messages page title
* Unread messages are indicated by bold text (Document Title) and a closed envelope icon 
* Messages are considered “read” when the user clicks on the item into the Document Detail page from their ## Messages inbox  
* Section Messages inbox does not indicate unread messages 
* Message count shown on Section Messages should be number of TOTAL messages in box

## High Priority 
* Messages tagged as High Priority by their sender appear at the top of the inbox and are indicated with a red exclamation icon (not implemented yet) 

## Sent messages 
* Sent messages are visible in the Sent box for 7 days

## Messages Icons 
* If Unread - Bold with blue envelope icon
* If High Priority - Red exclamation point (not implemented yet) 
* If High Priority and Unread - Red exclamation point and bold (not implemented yet) 

# Document QC
* Docket:
  * Batched - Filed date - oldest to newest 
  * Served - Served date - newest to oldest
* Petitions: 
  * In Progress  - Filed date  - oldest to newest
  * Processed  - newest to oldest (based on processed time)

## QC Flow for Petitions 
* Petition is filed electronically, shows in Section Inbox and as unassigned
* Petition can also be sent in via paper, Petition’s clerk enters the data sent by petitioner
* Petition gets assigned to clerk, shows up in clerk’s Inbox, and in Section Inbox with clerk assigned
* Petition gets batched for IRS, moves from Inbox to Backed for IRS tab (Individual and Section)
* Petition batch gets sent to IRS automatically once a day, moves to Served tab (individual and Section)
* Once Petition batch gets sent to IRS a message is automatically generated and sent to the petition’s clerk informing them that they have a petition confirmation ready to be printed for a paper filer.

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

## QC Icons 
### Petitions
* If Unread - Bold with closed envelope icon
* If Recalled - Red clock icon
* If Recalled and Unread - Red clock icon and bold
* If Batched for IRS - Yellow clock
* If Unassigned - Yellow question mark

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

## High Priority 
* High priority document QC items are indicated with a red exclamation icon (not implemented yet)
* Any document filed in a case that is calendared for trial, hearing, pretrial conference or oral status reports should automatically be tagged as high-priority. The high-priority items should be further prioritized by trial/hearing date. Closest trial/hearing date first then second closest etc. (not implemented yet)


# Docket Record 
* Default sort for docket record is oldest activity to newest (chronological) 
* A new docket entry is created upon submission of an external document 
* Filed By columns display order for multiple parties is Petitioner, Petitioner Counsel & Respondent 
* Document title link is active for internal and external users. For internal users, link opens the Document Detail page. For external users, link opens the document PDF. Public users do not have access to the link.
* Docket entries initiated during petition QC are added to the docket record upon "Serve to IRS" (example, changes to case caption or docket number during QC)
* Docket entries can be edited by internal users at any time during the case (not implemented yet)
* Docket entries can be deleted by internal users (not implemented yet)
* Request for Place of Trial is listed as an event docket entry with no document link if the place of trial was entered as metadata. If a paper Request for Place of Trial document is received, the docket entry contains a document link and functions the same as any electronically filed document 


## Document Title (Docket Record) 
* Order of docket entry information: [Concatenated Document Title] [Additional Line 1 (C/S 04/17/19)(Attachment(s)) (Objection) (Lodged) Additional Line 2 

# Case detail page 

* Updates to case metadata are immediately visible on the Case Detail page when information is saved 


# Docket number 

* Do not display leading zeros in docket number or URL
* Searching docket number does not require leading zeros 


# Case Caption 

* When case is created, the case caption is automatically generated based on party type and party contact information
* Upon case creation, the link between party type and contact info and the case caption is broken and the caption must be manually edited from the Case Detail or Document Detail pages - changing the party type will no longer update the caption


# Paper Petitions 
* The message thread created when a document is uploaded is populated by the date/time the message was created in the system 
* Filed By Time = set to midnight EST 

**Filed By [party]for Petitions**
* Filed By [party] = is NOT generated by the party type and contact fields ; will be populated by what is manually entered in the Case Caption field on the petition form 
* These filed by changes apply to all documents submitted with the petition (ODS, RQT, etc.) 

**Mailing date**
* free text field for postmarked date, etc. - displays on coversheet 

#### Received Date and Filing Date 
**Paper**
* When a court user is uploading a peper document, they're asked to put ina  received date. That received date entered should be saved as both the received date and the filed date or lodged date, depending on what the user selects.
* Recieved date and filed date both show up on the cover sheet.
* If the user then edits the date on the docket record (this story), the filed date or lodged date updates on the backend and a new cover sheet is generated that has the original received date and the new filed or lodged date.

**Electronic**
* The received date is automatically time stamped and that date on the backend should be both received and the filed or lodged date.
* Received date and filed/lodged date both show up on the original cover sheet.
* If the user then edits the date on the docket record (this story), the filed date or lodged date updates on the backend and a new cover sheet is generated that has the original received date and the new filed or lodged date.

**Docket Record**
* Both paper and electronic - date that shows on the docket record is the Filed Date (edited) 






# Service of documents

* Confirm any service activity(confirmation modal)

# Automatically Generated Notices
#### Petitioner Address / Phone Changes 
* When a petitioner's address or phone number is changed, the system generates a Notice of Change of Address/ Notice of Change of Telephone Number/ Notice of Change of Address and Telephone Number 
* Notice is automatically served to all electronic service parties 
* If there is a party on the case who receives paper service, a work item is generated and displays in the Docket Section Document QC 

#### Docket Clerk updates address / phone number 
* When a petitioner's address or phone number is changed, the system generates a Notice of Change of Address/ Notice of Change of Telephone Number/ Notice of Change of Address and Telephone Number 
* Notice is automatically served to all electronic service parties 
* If there is a party on the case with paper service, the system displays modal prompting the clerk to print the document

#### Notice of Docket Change 
* If there is a party on the case with paper service and a notice of docket change is generated, the system displays modal prompting the clerk to print the document


# Case Statuses

* External users (petitioner, practitioner, IRS attorney) should never see cases statuses
* Full list of case statuses can be found here https://docs.google.com/document/d/1qhxASEKuzcPp99rTfCVkYbi6hVKS1pPPIgn5MvEWFPM/edit?usp=sharing


# Orders

## Creating an Order 
* Orders can be created by internal user 
* A draft order does not appear on the docket record; it only displays in the Draft Documents tab for the case
* Edit orders is only for internal court users 
* Court user can edit and save an in-progress order
* Any court user can review an in-progress order that was created by another court user (preview PDF)
* Court user can save an in-progress order, return at a later date, continue drafting the order and save again
* Court user can change data that they previously entered in their draft order

## Orders - Add Docket Entry for Order / Save Docket Entry for Order
* Docket clerk / Clerk of Court / Petitions Clerks only can view "Add Docket Entry" button on draft order page
* Docket clerk / Clerk of Court/ Petitions Clerks can add a docket entry for the court-issued document
* Docket clerk / Clerk of Court - Doc type list includes all court-issued document (not external document) event codes  
* Petitions Clerk - Doc type only includes "O" event code 
* Add Docket Entry screen for court-issued documents prepopulates the selected document type 
* Docket clerk / Clerk of Court/ Petitions clerk saves the order but does not serve, at that point it appears on the docket record and is no longer in draft documents tab. Docket clerk clicks into it and goes to the Edit Docket Entry screen. Any other internal user clicks into it and goes to a doc detail page where they see just the PDF and messages. 

## Serve Order 
* Docket clerk / Clerk of Court/ Petitions Clerk only sees Serve to Parties button on Add Docket Entry (Court-Issued Doc) and Saved Docket Entry screen 

**On serve (all electronic service)**
* Navigates back to docket record 
* Filed date displays as current date on docket record 
* Served column displays with current date on record 
* Parties column displays "B" on record 
* Served stamp (Served or Entered and Served) is added to first page (bottom-center) of PDF 
* Electronic service emails are sent to e-service parties 
* Served date/time is displayed on Document Detail screen 

**On serve (with paper service)**
* Navigates to Print Paper Service Documents screen
* Same functionality as above 

# Orders Needed Summary

* The Petitions Clerk can easily see and print a summary of all of the orders that need to be issued
* Court users can return to the system at a later date and see the summary of orders
* If petition is recalled and QC form edited the summary displays the updated list of orders

# Success and error messages

* Always appear at the top of the screen, under the Case detail page header (docket number) with user always scrolled back to the top
* Include summary of what's happened as well as instructions or messages about what to do next
* All success and error messages have the manual "dismiss" action EXCEPT validation errors, which disappear after the action has been re-tried and no more errors exist


# User Views 

* Case information that is displayed for each user types is documented here: https://docs.google.com/spreadsheets/d/1QcYdz7UY91JJAPNjpMPLHUAtNoHccQbtiL1hJBvHGdo/edit?usp=sharing
* Care Of line is considered part of the Address field set 

# Document Detail Page 
### Document Info Tab 
* For the Petition document, the Document Info tab should be visible only when the case is in the following statuses: 
  * New - Fields are editable 
  * Batched for IRS - Fields are read-only 
  * Recalled - Fields are editable 
In all other case statuses, the Document Info tab should be hidden 

### Document Detail - Messages 
* All messages include options to View History, Complete, and Sent EXCEPT for the initial petition message, which does not have the option to Complete or Send 
* When the batch process runs and case status is updated to General Docket, the petition message thread is completed, and is visible on the Completed tab on the Document Detail page
* Messages are indicated by a blue outline, which is visible when the page is accessed by clicking on that message from the Messages Inbox. 

# External Filings 

## Inclusions 
* If Certificate of Service is included, it displays on docket entry as C/S MM/DD/YY

## Objections 
* Objection questions is required for all documents in the Motions category, Motion to Withdraw Counsel, Motion to Withdraw as Counsel, and Application to Take Deposition

## Supporting Documents 
* A supporting document (Affidavit, Brief, Declaration, Memorandum, Unsworn Declaration under Penalty of Perjury) may be filed in conjunction with a primary document OR as a standalone document filing 
* Supporting documents filed with a primary document or secondary document create a separate docket entry when submitted 
* Order of docket entries when multiple documents are filed together: Primary Document, Primary Supporting Document, Secondary Document, Secondary Supporting Document 

# Add Docket Entries - Internal Paper Filings 
* Document type select component - user can enter in the event code or document title; matching event codes should be listed first in results 

**Mailing date**
* free text field for postmarked date, etc. - displays on coversheet 

# Deadlines 
## Deadlines Report 
* Defaulted to today's date 
* Deadline table is sorted by docket number (oldest to newest) 
* When date range is selected, table is sorted chronologically by due date, and then by docket number 


# Calendar 

## Trial Session Statuses 
* New Trial Session = trial session that has not been ‘set’
* Open Trial Session = trial session that has been set and contains any “Open” cases independent of date 
* Closed Trial Session = trial session with no “Open cases (all cases are inactive) independent of date

## Editing Trial Session 
* Trial session details can be edited anytime before the Start Date of the session 
* Trial session can be deleted before the calendar has been set ; cannot be deleted once calendar is set 


## Setting a Case for Trial 
### Option 1 - Case is included in Eligible Cases list for an existing trial session 
* Cases with the status of "General Docket (At Issue) - Ready for Trial" with no blocks or pending items, will be included in the list of Eligible Cases for an existing trial session in the requested trial location 
* L and P case types get prioritized before any other type of case; and then sequentially based upon the date petition was filed (FIFO)
* When trial session is set (calendared) - eligible cases will be set for trial, in priority order, until they reach the max number of cases for that session

### Option 2 - Case is manually added to a set trial session 
* User manually adds a case to a trial session that is already set 
* Case appears in Open Cases, but does not impact any other cases on the trial session 
* Can be added to a case in the requested trial location OR any trial location 

### Option 3 - Case is set as high priority for next available trial session (not calendared)
* Used to be called "white carding" 
* User manually sets case as high priority 
* Case is added with priority to the Eligible List for the next available trial session in the requested trial location (trial session may or may not have already been created - case will be added to eligible case list when the trial session is created) 

### Option 4 - Case is set as high priority for specific existing trial session (not calendared) 
* User selects which existing trial session they want the case to be added to 
* Case is added with priority to the Eligible List for the selected trial session 
* Can be added to a case in the requested trial location OR any trial location 

#### Assigned Judges 
* Case is assigned to a judge at all times 
* New, Batched for IRS, Recalled, General Docket (Not At Issue), General Docket - At Issue- Ready for Trial cases are assigned to the Chief Judge 
* Other case statuses are assigned to a selected judge
* The assigned judge and the trial session judge do not have to be same (although they normally will be)
* Chief Judge role is not tied to a user login - a judge acting in the Chief Judge capacity can have cases assigned to them as their judge user login and have cases assigned to the Chief Judge role 

### Closing a Trial session 
* When all cases on a trial session are moved to "Inactive" state, the trial session automatically becomes Closed and is displayed on the Closed tab 


# Search
* Can search by docket number or petitioner name
* When searching by docket number, name fields are cleared and vice versa 
 
## Search by Docket Number
* Must be in format XXX-XX (including year) 
* Exact match goes directly to Case Detail 
* No match displays "No match" messaging 
* Available to unauthenticated users, practitioners, respondent, and internal users 
* Not available to authenticated petitioners

## Search by Name 
* if there is an exact match, displays exact match as first results, with fuzzy results below 
* If only one match, search result is still displayed in table (does not go directly to Case Detail) 
* If more than one match, displayed in order of relevancy (determined by elasticsearch) 
* Results include any names that are included in the case caption (may not be the "petitioner")  

# Sealed Cases 
* Docket clerk / clerk of court roles only have access to seal a case 
* Sealed case is not visible in public search by name 
* Sealed case is visible by public docket number search - with only docket number displayed 