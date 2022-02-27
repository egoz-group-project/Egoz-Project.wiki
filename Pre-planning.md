# Use Case UML
![](https://github.com/egoz-group-project/EgozProject/blob/main/wiki_images/UML1.jpg)

# Use Case Templates
### Name: Make a payment for membership or donation

Brief Description: The user will have the possibility to make a payment that is linked to the organization. This payment will be registered as a donation or as a membership payment. 

players: Admin, User, Database, Payment method

preconditions: Log in successful

Basic flow:
1) click on the Donation button on the home screen
2) donation screen pops up
3) press the "Donation" button 
4) Redirecting to donation platform/website
5) Inserting payment method
6) receiving donation payment
7) redirecting back to the app
8) pop up a message the donation received
9) save changes into Database

alternate flow:

3) press "renew membership"
4) Redirecting to donation platform/website
5) Inserting payment method
6) receiving donation payment
7) redirecting back to the app
8) pop up a message the Membership extended
9) save changes into Database

       
exception flow:

post-conditions: user has paid or donated the organization

### Name: Manage Users

description: the admin would be able to add a user, delete a user or change a user's information 

players: admin, database

preconditions: logged in successfully as an Admin. 

Basic flow:
1) click on the menu
2) menu pops up
3) click on manage users
4) manage users' setting show up
5) search for a user
6) click the user
7) user information shows up
8) change the information
9) save the changes into the database

alternate flow:

alternate 1:

8) delete / block a user
9) update the database

alternate 2:

5) click on add a user
6) user information shows up 
7) fill in user information
8) click add to save the user to the database

exception flow:
	1)if the user already exists when trying to add a user alert the admin that the user is already in use
	2)if the user does not exist when deleting a user alert the admin that the user does not exist


post-conditions: changed a users status


### Name: Open forum

Brief description: Each user will be able to open a forum for a specific purpose of his choice, whether it is a forum for talking about politics, the unit, jobs, and so on...

players: user, admin, DB

preconditions: Log in successful 

Basic flow:

1) Click on menu
2) Click on forums
3) Click on open forum 
4) Write a title and description for the forum and click on Post

alternate flow:----

exception flow: If the forum is not given a name and description, the app will mark the missing information in red and require the user to complete it


post-conditions: The forum is given a name and description


### Name: Upload Job

description:
  The user will be able to upload a job page.
  The user will be able to upload a file or write down details such as workplace and job scope.
  Or conditions for a job candidate
  
players: 
  app user
  
preconditions:
 Log in successful
 
Basic flow:

1) Select menu
2) The possible actions appear
3) Selecting the jobs page
4) Select "upload Job"
5) select type of job
6) upload job
  
alternate flow: ----
  
exception flow: ----

post-conditions:
The job appears on the jobs page


# Requirments:
### Non-Functional:

1. Every action will be at most five clicks after successful login
2. The application will save user information for re-entry purposes. 
3. The system will have the official organization colors

### Functional:

1. The system will support 2 user types: Users and Admin
2. The system will support both android and IOS systems
3. The system requires an active internet connection
4. The default language is Hebrew. 
5. The system will support user identification via email and password.

