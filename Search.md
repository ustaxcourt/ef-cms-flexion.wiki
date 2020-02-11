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