**Current Use Cases**
***
TEMPLATE

Use Case Name : “”  
Participating Actors :   
Goal :   
Trigger :   
Precondition :   
Postcondition :   

Basic Flow:  
Exceptions:  

Qualities : Not available at this time.  
Constraints   
Includes :   
Extends : Not available at this time.  
Notes :   
Open Issues : Not available at this time.

***

Use Case Name : “1) Patient Record Problem”

***
Participating Actors : Patient  
Goal : Patient should be able to record a problem in the app.  
Trigger : Patient hits a “Record Problem” Button.  
Precondition : Patient has a problem, and knows the information they want to record.  
Postcondition : On Success, a new problem should be listed with the problem the user recorded.

Basic Flow:
1)	System shows fields for user to include date, title, and brief description of problem.
2)	User inputs a brief description, title
3)	User selects a date. 
4)	System saves the users record.

Exceptions:
2) If the brief description is not brief.
2.1) System should display an error telling description is not brief. 
2.2) User dismisses prompt and shortens description.

3) If a date is not specified, the date should default to current date.

Qualities : Not available at this time.  
Constraints : Date should be a standard Iso8601 format. Brief description should be character length limited.  
Includes : US 01.01.01, US 01.01.02, US 01.01.03  
Extends : Not available at this time.  
Notes :  
Open Issues : Not available at this time.  
