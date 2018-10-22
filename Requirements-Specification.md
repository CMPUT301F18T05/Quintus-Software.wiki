**This information will likely evolve and will be maintained throughout the project.**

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

***
Use Case Name : “0) Login” 
***
 
Participating Actors : Patient and Care Provider 
Goal : User logins to the app.  
Trigger : User clicks login button.  
Precondition : User needs to have user id.  
Postcondition : On success, System opens the welcome screen for the role selected.  

Basic Flow:  
1) User selects option to login.  
2) System prompts the user for user id and role.   
3) User enters user id, selects the role and clicks login.
4) System displays the welcome screen for selected role
 
Exceptions:  
3) if user id does not exist or if the correct role is not selcted
3.1) System displays message with corresponding one or both errors
3.2) Return to main page

Constraints : Not available at this time.   
Includes : Not available at this time.
Extends : Not available at this time.  
Notes : User id and name should not be editable.    
Open Issues : Not available at this time.

***
Use Case Name : “1) Create User Profile” 
***
 
Participating Actors : Patient and Care Provider 
Goal : Patient or care provider creates a user profile.  
Trigger : User clicks create new user profile button.  
Precondition : User has contact information.  
Postcondition : System creates a user profile with the data entered.  

Basic Flow:  
1) User selects option to create profile.  
2) System prompts user for data such as user id, name, email address, phone number and role.   
3) User enters data for user id, name, email address, phone number and role.
4) User clicks the save button  
5) System creates a new user account for specific role with data entered.
 
Exceptions:  
4) If user id is not unique or at least 8 characters long.
4.1) Prompt user for unique and at least 8 characters long user id.
4.2) Return to 2 with data intact.

Constraints :    
Includes : US 03.01.01, US 03.01.02, US 03.01.03
Extends : Not available at this time.  
Notes : Not available at this time.    
Open Issues : Not available at this time.

***
Use Case Name : “2) Edit User Profile” 
***
 
Participating Actors : Patient and Care Provider 
Goal : User edits the contact information in user profile.  
Trigger : User clicks view my profile button.  
Precondition : User needs to know the new contact information.  
Postcondition : System updates the user profile with new contact information.  

Basic Flow:  
1) User selects option to view my profile.  
2) System displays a new window with user id, name, current email address and phone number.   
3) User modifies data for updated email address or/and  phone number.
4) User clicks the save button
5) System updates the profile of the user with the modified data.
 
Exceptions:  Not available at this time.
Constraints :    
Includes : US 03.02.01
Extends : Not available at this time.  
Notes : User id and name should not be editable.    
Open Issues : Not available at this time.

***

Use Case Name : “3) Patient Record Problem”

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
2 ) If the brief description is not brief.  
2.1) System should display an error telling description is not brief.   
2.2) User dismisses prompt and shortens description.  

3 ) If a date is not specified, the date should default to current date.  

Qualities : Not available at this time.    
Constraints : Date should be a standardized format. Brief description should be character length limited.    
Includes : US 01.01.01, US 01.01.02, US 01.01.03    
Extends : Not available at this time.    
Notes :    
Open Issues : Not available at this time.  
***

Use Case Name : “4) Select Problem and Edit”  
***

Participating Actors : Patient  
Goal : Patient edits a selected problem from a list..   
Trigger : Patient selects an option to view problems.   
Precondition : User knows which problem they want to edit.  
Postcondition : Modified problems is saved.  

Basic Flow:  
1) System displays a list of problems.  
2) User selects a problem to edit.    
3) System will show details of the problem.  
4) User selects option to edit problem. [Extension Point]
5) System prompts for a title
6) User inputs a title 
7) System prompts for a description
8) User inputs a description
9) System prompts for date
10) User selects a date
11) System will save the problem with changes. 

Exceptions:  
1 ) If there are no past problems   
1.1) System will show user that there are no past problems.   

4 ) User selects option to delete problem.   
4.1) System deletes the problem.   

6 ) Title is longer than 30 characters   
6.1) System tells user that title is longer than 30 characters.  
6.2) Return to step 5.   

8 ) Description is longer than 300 characters.  
8.1) System tells user that description is too long.  
8.2) Return to step 7.   

Qualities : Not available at this time.  
Constraints   
Includes : US 01.02.01, US 01.03.01, US 01.04.01, US 01.01.02, US 01.01.01, US 01.01.03, US 01.05.01   
Extends :   
Notes : This case should have the same constraints as Case 1
Open Issues : Not available at this time.  

***
Use Case Name : “4.1 Extension: Add Special Data”     
***

Participating Actors : Patient   
Goal : Add special data (location, photo, and comments)   
Trigger : Patient has selected a problem to edit   
Precondition : Patient has location and photo ready to be added to problem.   
Postcondition : Data is added to problem and saved in System  

Basic Flow:    
1) System prompts for photo.  
2) User selects photo to be uploaded  
3) System prompts for location.  
4) User enters location  
5) System prompts for comment  
6) User enters comment.  
7) System saves problem.  

Exceptions:  
2 ) Photo is too large  
2.1) System tells user that photo is too large and prompts for another.  
2.2) Return to 1  

6 ) Comment is longer than 300 characters. 
6.1) System tells user that comment is too long  
6.2) Return to 5  

Qualities : Not available at this time.  
Constraints   
Includes :   
Extends : Use Case “4”   
Notes :   
Open Issues : Not available at this time.  

***
Use Case Name : “4.2) Patient Adds Photo to Record Extends 4" 
***
 
Participating Actors : Patient  
Goal : Patient Adds a photo to a record.  
Trigger : Patient selects option to add a photo.  
Precondition : Patient has a record for a problem that exists.  
Postcondition : Patients selected record has a photo.  
Basic Flow:  
1) User selects option to add photo.    
2) System prompts user to take photo.   
3) User takes photo of the problem.   
4) System adds photo to record, and saves it.   

Exceptions:  
2 ) Selected record has maximum ammount of possible photos.
2.1) System tells user that they have reached maximum ammount of photoes, and may not add anymore.
2.2) Return to 1

4 ) Photo is larger than 65536 bytes.  
4.1) System prompts user to retake photo  
4.2) Return to 2  
Qualities : Not available at this time.  
Includes : US 02.06.01, US 09.01.01, 09.01.02, 09.03.01  
Extends : Extends Use Case 4.    
Notes : Patient should have a suggestion to take photos of the same area/ angle as previous photos in previous records.  
Open Issues : Not available at this time.  

***
Use Case Name : “4.3 Patient Adds Geolocation to Record”  
***

Participating Actors : Patient  
Goal : Patient Adds a geolocation to a record.  
Trigger : Patient selects option to add a geolocation.  
Precondition : Patient has selected a record for a problem that exists.  
Postcondition : Patients selected record has a geolocation.
Basic Flow:  
1) User selects option to add geolocation.    
2) System prompts user to select geolocation from a map.   
3) User selects location on a map   
4) System adds geolocation to record, and saves it.   

Exceptions:  
4 ) User has a previous geolocation for the record.    
4.1) System tells the user that the old geolocation will be lost.  
4.2) System saves new geolocation over old one.  
4.3) Return to 1.   
Qualities : Not available at this time.  
Includes : US 02.03.01, US 10.01.01  
Extends : Not available at this time.  
Notes : Patient should have a suggestion to take photos of the same area/ angle as previous photos in previous records.  
Open Issues : Not available at this time.  

***
Use Case Name : “4.4 Patient Adds Body Location to Record”  
***

Participating Actors : Patient  
Goal : Patient Adds a geolocation to a record.  
Trigger : Patient selects option to add a geolocation to a record..  
Precondition : Patient has selected a record for a problem that exists.  
Postcondition : Patients selected record has a geolocation.   
Basic Flow:   
1.	User selects option to add body location to record.  
2.	System prompts user to take image of front body location.     
3.	User takes a photo of the front body location.   
4.	System prompts user to mark on body location photo, where the problem is.     
5.	User marks body location photo to indicate problem area.   
6.	System displays marked photo and prompts user to input if photo is correct.  
7.	User indicates if marked photo is correct.  
8.	System prompts user to take image of back body location.     
9.	User takes a photo of the back body location.   
10.	System prompts user to mark on body location photo, where the problem is.     
11.	User marks body location photo to indicate problem area.   
12.	System displays marked photo and prompts user to input if photo is correct.  
13.	User indicates if marked photo is correct.  
14.	System saves body location image to the record.
  
Exceptions:  
10 ) User indicates that photo is incorrect.  
10.1) Return to 2  

7 ) User indicates that photo is incorrect (either bad photo or marking).  
7.1) Return to 2.      
13 ) User indicates that photo is incorrect (either bad photo or marking).  
13.1) Return to 8.      
14 ) System is offline when system saves image.
14.1) System should save images to local device, and try to upload again later.

Qualities : Not available at this time.  
Includes : US 02.04.01, US 11.01.01, US 11.02.01, US 11.03.01, US 11.04.01, US 08.01.01  


***
Use Case Name : “5) User Creates a Problem Record” 
***
 
Participating Actors : Patient  
Goal : Patient adds a record to a problem.  
Trigger : Patient selects a problem.  
Precondition : Patient knows which problem they want to add a record too.  
Postcondition : System saves a record.  

Basic Flow:  
1) User selects option to add a record.  
2) System prompts user for data such as geo-location, body location, title and comment.   
3) User enters data for locations, title and comment.  
4) System will optionally prompt for a photo.
5) User can take a photo of the problem area if they please.
6) System saves this information, and gives it a timestamp.   
 
Exceptions:  
3) If data for title and comment are empty or too long  
3.1) Prompt user for non empty data below a character limit  
3.2) Return to 2 with data intact.

Constraints :    
Includes : US 02.02.01, US 02.03.01, US 02.04.01, US 02.05.01, US 02.06.01, US 02.08.01
Extends : Not available at this time.  
Notes : On step 5, when user takes photo, there should be a guide on how to take the photo properly.   
Open Issues : Not available at this time.

***
Use Case Name : “6) Adding Patient” 
***
 
Participating Actors : Care Provider 
Goal : Add a patient to list of patients.  
Trigger : User clicks add patient button.  
Precondition : User needs to know the user id for patient.  
Postcondition : System adds and updates the list of patients with new patient.  

Basic Flow:  
1) User selects option to add patient.  
2) System prompts the user for user id.   
3) User enters the user id.
4) User clicks the add button
5) System adds the patient to the list.
6) System updates the view list of patients.
 
Exceptions:
4) if the user id is not valid or user id already in the list
4.1) display the correct error message to the user
4.2) Return to 2.

Constraints :    
Includes : US 07.01.01
Extends : Not available at this time.  
Notes : For now assuming that the user id entered will be a patient.    
Open Issues : Not available at this time.

***
Use Case Name : “7) Adding New Comment Records” 
***
 
Participating Actors : Care Provider 
Goal :  Add comment records to selected patients problems.  
Trigger : User clicks on a patient name for the list of patients.  
Precondition : User needs to know the patient's name.  
Postcondition : System adds the comment records for the selected patient.  

Basic Flow:  
1) System displays the list of patients.
1) User selects a patient from the list of patients.  
2) System displays the list of problems.   
3) User selects the problem from the list of problems.
4) System displays the problem with title, body part, date started and description. 
5) User clicks the view record button.
6) System displays the list of records.   
7) User selects the record from the list of records.
8) System displays the record with title, photos, map of location and comment. 
9) User clicks the add comment button.
10) System prompts the user to enter the comment.
11) User enters the comment and clicks the save button.
12) System adds the comment records for the selected patients problem.
 
Exceptions:
2) if the user clicks the button patient profile 
2.1) display the contact information of the patient
2.2) Return to 2.

4) if the user clicks the button records map
4.1) display new window with geo location for the record on a map
4.2) Return to 3.

8) if the user clicks on photos
8.1) display all the attached photograph for the record
8.2) Return to 8.

Constraints :    
Includes : US 02.01.01, US 02.07.01, US 03.03.01, US 06.01.01, US 07.01.02, US 07.01.03, US 09.02.01, US 10.02.01, US 10.03.01,
Extends : Not available at this time.  
Notes : Not available at this time.    
Open Issues : Not available at this time.

***
Use Case Name : “8) Searching” 
***
 
Participating Actors : Patient or Care Provider 
Goal : allow user to search for all problems or records with given keywords.  
Trigger : User clicks the search button.  
Precondition : User needs to know the keywords to search for.  
Postcondition : System displays the list of all problems or records related to the given keywords.  

Basic Flow:  
1) User selects the search box.  
2) System prompts the user for search keywords.   
3) User enters the keywords and clicks search icon.
4) System finds for all problems or record that contain all keywords.
5) System finds for all problems or records that are near a particular Geo-location or body-location.
6) System displays all find result.

Exceptions:
6) if system does not find any result
6.1) display the error message result not found

Constraints :    
Includes : US 04.01.01, US 04.02.01, US 04.02.01
Extends : Not available at this time.  
Notes : Not available at this time.    
Open Issues : Not available at this time.

***
Use Case Name : “9) View Slideshow”  
***
Participating Actors : Patient  
Goal : Patient sees a slideshow of pictures from a selected problem.  
Trigger : Patient selects a problem  
Precondition : Patient knows the problem they want to see, and that problem has pictures.  
Postcondition : Patient views slideshow.  
Basic Flow:  
1) System shows data for the problem.   
2) User selects option to see slideshow.   
3) System shows user a slideshow of the pictures in the problem.  
4) User taps anywhere to end slideshow   
5) System exits slideshow.  
Exceptions:  
3 ) There are no picture to be shown.  
3.1) System tells user that there are no pictures to be shown.  
3.2) Return to 5.  
Qualities : Not available at this time.  
Constraints   
Includes : US 02.10.01,  
Extends : Not available at this time.  
Notes :   
Open Issues : Not available at this time. 