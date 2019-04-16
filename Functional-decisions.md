# Access
* Public-facing pages will be optimized for smaller screens and be fully accessible (tested with screenreaders, keyboard navigation, etc)
* Internal Court pages will not be tested on smaller screens as their access is limited to laptops or desktops and will only be minimally tested for full accessibility (de-prioritized due to shortened timeframe for MVP)
* Internal Court pages will be optimized only for Google Chrome, as internal users will be told to access it this way (to eliminate timely cross-browser testing for MVP) 

# Tables

* Default sort order of work queues is oldest case (on top) to newest 
* Default sort for docket record is oldest activity to newest (chronological) - this is what court users need for their workflows


# Docket number 

* Do not display leading zeros in docket number or URL
* Searching docket number does not require leading zeros 


# Case Caption 

* When case is created, the case caption is automatically generated based on party type and party contact information
* Upon case creation, the link between party type and contact info and the case caption is broken and the caption must be manually edited from the Case Detail or Document Detail pages - changing the party type will no longer update the caption


# Service of documents

* Need a confirm action as an intermediary step between hitting "send" and actual send


# Statuses

* External users (petitioner, practitioner, IRS attorney) should never see cases statuses
* Statuses = New, Batched for IRS, Recalled, General Docket, ?more?


# Orders

* Order not required if STIN is absent from paper petitions


# Case detail page 

* Served options are "Respondent" "Petitioner" or "All parties" 
* Updates to case metadata are immediately visible on the Case Detail page when information is saved 


# Success and error messages

* Always appear at the top of the screen, under the Case detail page header (docket number) with user always scrolled back to the top
* Include summary of what's happened as well as instructions or messages about what to do next
* All success and error messages have the manual "dismiss" action EXCEPT validation errors, which disappear after the action has been re-tried and no more errors exist


# User Views 

* Case information that is displayed for each user types is documented here: https://docs.google.com/spreadsheets/d/1QcYdz7UY91JJAPNjpMPLHUAtNoHccQbtiL1hJBvHGdo/edit?usp=sharing
 

# Docket Record table 

* Docket record entries are in chronological order of the date they were filed/completed 
* Docket entries initiated during petition QC are added to the docket record upon "Serve to IRS" 
* Docket entries can be edited by internal users at any time during the case 
* Docket entries can be deleted by internal users

# Document Detail Page 
### Document Info Tab 
* For the Petition document, the Document Info tab should be visible only when the case is in the following statuses: 
  * New - Fields are editable 
  * Batched for IRS - Fields are read-only 
  * Recalled - Fields are editable 
In all other case statuses, the Document Info tab should be hidden 

# Messages 
### Petition creation message (the message thread created when the petition is uploaded)
* When the case status is changed to Batched for IRS, the petition creation message should be hidden from the pending messages on the Case Detail page, but is visible under In Progress on the Document Detail page
* When the case status is changed to Recalled, the petition creation message thread is visible on the case detail pending messages and under In Progress on the Document Detail page, and in the recalling user's inbox and section queue 
* When the batch process runs and case status is updated to General Docket, the petition creation message thread is completed, and is visible on the Completed tab on the Document Detail page