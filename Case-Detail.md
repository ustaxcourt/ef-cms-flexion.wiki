## Case Header 
**Docket number** 
* Do not display leading zeros in docket number or URL
* Searching docket number does not require leading zeros 

**Case Caption**
* When case is created, the case caption is automatically generated based on party type and party contact information
* Upon case creation, the link between party type and contact info and the case caption is broken and the caption must be manually edited from the Case Detail or Document Detail pages - changing the party type will no longer update the caption

**Case Statuses**
* External users (petitioner, practitioner, IRS attorney) should never see cases statuses
* Full list of case statuses can be found here https://docs.google.com/document/d/1qhxASEKuzcPp99rTfCVkYbi6hVKS1pPPIgn5MvEWFPM/edit?usp=sharin

**Assigned Judge**
* Case is assigned to a judge at all times
* New,General Docket (Not At Issue), General Docket - At Issue- Ready for Trial cases are assigned to the Chief Judge
* Other case statuses are assigned to a selected judge
* The assigned judge and the trial session judge do not have to be same (although they normally will be)
* Chief Judge role is not tied to a user login - a judge acting in the Chief Judge capacity can have cases assigned to them as their judge user login and have cases assigned to the Chief Judge role

## Docket Record 
* [Docket Record](https://github.com/flexion/ef-cms/wiki/Docket-Record) is the official record for the case, and is visible to all users, including the public (with limited permissions) 

## Deadlines 
* Displays all current deadlines on the case 

## In Progress 
#### Draft Documents 
* Court-issued documents (Orders, Notices, etc.) created by users are saved as drafts prior to being added to the Docket Record 
* Users can still edit document text, delete the document, and add or remove signatures while in a draft state 

#### Pending Messages 
* All active messages related to documents on a case are displayed under pending messages 
* When a message is completed, it is removed from the Pending Messages table

#### Pending Report 
* All documents tracked on the Pending Report for a case are displayed under pending report 
* Pending Report documents for a single case can also be printed in a print-optimized PDF

## Case Information
* Updates to case metadata are immediately visible on the Case Detail page when information is saved 

#### Petition Details 
* Docket Clerks / Clerk of the Court role is able to edit petition details from the Case Detail screen 
* Docket Clerks / Clerk of the Court role is able to seal a case (See [Sealed Cases](https://github.com/flexion/ef-cms/wiki/Sealed-Cases)) 

#### Trial information 
* Displays the current trial status of the case: 
  * Not Scheduled - case is not on any trial session 
  * Not Scheduled High Priority - case is on the eligible list for a trial session  
  * Scheduled - case is on the eligible list for a trial session that has not yet been set 
  * Calendared - case is on a trial session 

#### [Consolidated  Cases](https://github.com/flexion/ef-cms/wiki/Consolidated-Cases) 


#### [Statistics](https://github.com/flexion/ef-cms/blob/develop/wikiwiki/Statistics.md)

#### Petitioner 
* Petitioner tab consists of multiple tiles
     * Petitioner Contact info
       - 2 column layout
       - Party type [partytype]
       - Petitioner Mapping:
         [name]
         [address1]
         [address2]
         [address3]
         [city], [state] [postalCode]
         [phone number] 
         Service email
         [Service Preference]
     * Spouse Contact Info (when available)
       - Petitioner Mapping:
         [name]
         [address1]
         [address2]
         [address3]
         [city], [state] [postalCode]
         [phone number] 
         Service email
         [Service Preference]
     * Petitioner's Council
       - Petitioners Counsel information listed
       - Add council functionality  to search for and add a respondent council
       - Edit functionality available to internal court users
       - Petitioner's Council Mapping:
         [name][barnumber] (RT6789)
         [address1]
         [address2]
         [address3]
         [city], [state] [postalCode]
         [phone number] 
         Service email
         [Service Preference]
         Representing
         [petitioner]

     * Other Petitioners
        - Petitioner Contact tile size spans full width when no spouse contact available
        - displays under the main petitioner contact tile
        - Can display 4 contacts across if available
        - View additional Petitioners link will expand the other petitioner info tile to display the rest of the other petitioners if available
        -  When the other petitioner info tile is expanded view additional petitioners link changes to Hide Additional petitioners
        - MAPPING:
          [c/o][additionalName],  
          [title]
          [address1]
          [address2]
          [address3]
          [city], [state] [postalCode]
          [phone number] 
          [Service email]
          [Service Preference]

#### Respondent
* Respondent Counsel information listed
* Add council functionality  to search for and add a respondent council
* Edit functionality available to internal court users
* Respondent Mapping:
   [name][barnumber] (RT6789)
   [address1]
   [address2]
   [address3]
   [city], [state] [postalCode]
   [phone number] 
   [Service email]
   [Service Preference]     

#### Other 
* The Court has two specific instances where it allows a 3rd parties to join a case -- intervenors and participants. They are treated as parties, but are NOT a petitioner or respondent.
* When there is no Other filers in the case default message displays “There are no other filers in this case”
* Other Filer Info mapping: MAPPING:
   [otherFilername],
   [title] title displayed (Intervenor or Participant)
   [address1]
   [address2]
   [address3]
   [city], [state] [postalCode]
   [phone number] 
   [Service email]
   [Service Preference]
* Cannot be more than one intervenor, but there could be more than one participant.

## Notes
**Case Notes
* Case notes can be added/edited/deleted/viewed by all internal users
* These are procedural notes related to the case

**Judge's Notes
* Judge's notes are visible only to the Judge who created the notes and their chambers

# Sealed Cases 
* Docket clerk / clerk of court roles only have access to seal a case 
* Sealed case is not visible in public search by name 
* Sealed case is visible by public docket number search - with only docket number displayed 