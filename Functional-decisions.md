# Access
* Public-facing pages will be optimized for smaller screens and be fully accessible (tested with screenreaders, keyboard navigation, etc)
* Internal Court pages will not be tested on smaller screens as their access is limited to laptops or desktops and will only be minimally tested for full accessibility (de-prioritized due to shortened timeframe for MVP)
* Internal Court pages will be optimized only for Google Chrome, as internal users will be told to access it this way (to eliminate timely cross-browser testing for MVP) 

# Messages 
* Default sort order of messages is newest to oldest  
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

## High Priority 
* Messages tagged as High Priority by their sender appear at the top of the inbox and are indicated with a red exclamation icon 

## Sent messages 
* Sent messages are visible in the Sent box for (7 days??)

## Messages Icons 
* If Unread - Bold with blue envelope icon
* If High Priority - Red exclamation point
* If High Priority and Unread - Red exclamation point and bold

# Document QC
* Default sort order of work queues is oldest case (on top) to newest  

## QC Flow for Petitions 
* Petition comes in (automatic or paper scan), shows in Section Inbox and unassigned
* Petition gets assigned to clerk, shows up in clerk’s Inbox
* Petition gets batched for IRS, moves from Inbox to Backed for IRS tab
* Petition batch gets sent to IRS automatically once a day, moves to Served tab
* No system message is created (nothing shows on case detail under “In progress”) 

## QC Flow for Docket 
* Document comes in, shows in Section Inbox and unassigned
* Document gets assigned to clerk, shows up in clerk’s Inbox
* Clerk performs QC action, document is moved to Processed tab
* No system message is created (nothing shows on case detail under “In progress”) 

## QC Icons 
### Petitions
* If Unread - Bold with closed envelope icon
* If Recalled - Red clock icon
* If Recalled and Unread - Red clock icon and bold
* If Batched for IRS - Yellow clock
* If Unassigned - Yellow question mark

### Docket
* If Unread - Bold with closed envelope icon
* If High Priority - Red exclamation point (could be shown in Inbox or Processed tab) 
* If High Priority and Unread - Red exclamation point and bold
* If Unassigned - Yellow question mark

## Unread items 
* Unread document QC items are indicated by bold text (Document title) and a closed envelope icon 
* Documents are considered “read” when the user clicks on the item into the Document Detail page from their Document QC inbox  
* Section Document QC inbox does not indicate unread messages 

## High Priority 
* High priority document QC items are indicated with a red exclamation icon 
* Any document filed in a case that is calendared for trial, hearing, pretrial conference or oral status reports should automatically be tagged as high-priority. The high-priority items should be further prioritized by trial/hearing date. Closest trial/hearing date first then second closest etc.

## Other Indicators 
* Unassigned document QC items are indicated with a yellow question mark icon 
* Recalled petitions are indicated with a red clock icon 
* Petitions batched for the IRS are indicated with a yellow clock icon  

## Petitions 
* All new petition filings appear in the Petitions Section Document QC
* Petitions with the case status "Batched for IRS" are displayed in the Batched for IRS tab of the Petitions Document QC 
* Petitions that have been served to the IRS appear in the Served tab of the Petitions Document QC 

## Docket 
* All new external filings after the Petition is served to IRS appear in the Docket Section Document QC 
* Docket Section Document QC inbox is visible to all court users except the Petitions Section. Court users outside of the Docket section see a variation of the Docket Document QC inbox 


# Docket Record 
* Default sort for docket record is oldest activity to newest (chronological) - this is what court users need for their workflows
* Filed By columns display order for multiple parties is Petitioner, Petitioner Counsel & Respondent 
* Document title link is active for internal and external users. For internal users, link opens the Document Detail page. For external users, link opens the document PDF. Public users do not have access to the link.
* Docket entries initiated during petition QC are added to the docket record upon "Serve to IRS" 
* Docket entries can be edited by internal users at any time during the case 
* Docket entries can be deleted by internal users
* Request for Place of Trial is listed as an event docket entry with no document link if the place of trial was entered as metadata. If a paper Request for Place of Trial document is received, the docket entry contains a document link
* A new docket entry is created upon submission of an external document 

## Document Title (Docket Record) 
* Order of docket entry information: [Concatenated Document Title] [Additional Line 1 (C/S 04/17/2019) (Exhibit(s)) (Attachment(s)) (Objection) (Lodged) Additional Line 2 

# Case detail page 

* Served options are "Respondent" "Petitioner" or "All parties" 
* Updates to case metadata are immediately visible on the Case Detail page when information is saved 


# Docket number 

* Do not display leading zeros in docket number or URL
* Searching docket number does not require leading zeros 


# Case Caption 

* When case is created, the case caption is automatically generated based on party type and party contact information
* Upon case creation, the link between party type and contact info and the case caption is broken and the caption must be manually edited from the Case Detail or Document Detail pages - changing the party type will no longer update the caption


# Paper Petitions 
**Date Received/Filed by Date**
* populates the "Filed By" field on the docket record, Document Detail page, and both the Received and Filed dates on the cover sheet 
* The message thread created when a document is uploaded is populated by the date/time the message was created in the system 
* Filed By Time = set to midnight EST 

**Filed By [party]**
* Filed By [party] = is NOT generated by the party type and contact fields ; will be populated by what is manually entered in the Case Caption field on the petition form 
* These filed by changes apply to all documents submitted with the petition (ODS, RQT, etc.) 

# Service of documents

* Need a confirm action as an intermediary step between hitting "send" and actual send


# Case Statuses

* External users (petitioner, practitioner, IRS attorney) should never see cases statuses
* Full list of case statuses can be found here https://docs.google.com/document/d/1qhxASEKuzcPp99rTfCVkYbi6hVKS1pPPIgn5MvEWFPM/edit?usp=sharing


# Orders

* Order not required if STIN is absent from paper petitions


# Success and error messages

* Always appear at the top of the screen, under the Case detail page header (docket number) with user always scrolled back to the top
* Include summary of what's happened as well as instructions or messages about what to do next
* All success and error messages have the manual "dismiss" action EXCEPT validation errors, which disappear after the action has been re-tried and no more errors exist


# User Views 

* Case information that is displayed for each user types is documented here: https://docs.google.com/spreadsheets/d/1QcYdz7UY91JJAPNjpMPLHUAtNoHccQbtiL1hJBvHGdo/edit?usp=sharing
 

# Document Detail Page 
### Document Info Tab 
* For the Petition document, the Document Info tab should be visible only when the case is in the following statuses: 
  * New - Fields are editable 
  * Batched for IRS - Fields are read-only 
  * Recalled - Fields are editable 
In all other case statuses, the Document Info tab should be hidden 

### Document Detail - Messages 
* All messages include options to View History, Complete, and Sent EXCEPT for the initial petition message, which does not have the option to Complete or Send 
* The initial petition message is completed when the petition is served to the IRS 
* When the case status is changed to Batched for IRS, the initial petition message should be hidden from the pending messages on the Case Detail page, but is visible under In Progress on the Document Detail page
* When the case status is changed to Recalled, the initial petition message thread is visible on the case detail pending messages and under In Progress on the Document Detail page, and in the recalling user's inbox and section queue 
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
* Supporting documents inherit the date received, filing status, filing parties for their parent document 
* Document type select component - user can enter in the event code or document title; matching event codes should be listed first in results 

**Date Received field**
* populates the "Filed By" field on the docket record, Document Detail page, and both the Received and Filed dates on the cover sheet 
* The message thread created when a document is uploaded is populated by the date/time the message was created in the system 

# Deadlines 
## Deadlines Report 
* Defaulted to today's date 
* Deadline table is sorted by docket number (oldest to newest) 
* When date range is selected, table is sorted chronologically by due date, and then by docket number 
