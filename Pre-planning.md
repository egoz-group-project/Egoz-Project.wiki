# Use Case UML
![](https://github.com/egoz-group-project/EgozProject/blob/main/wiki_images/UML1.jpg)

# Use Case Templates
### Upload Job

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




### Open forum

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



### Purchase In Store

description: The user will be able to make a purchase in the on-line store

players: User, Admin, Data base, Out-Source payment

preconditions: user logged in succesfully

Basic flow:

	1) Click On Menu
	2) Click on Store
	3) Choose wanted item for purchase
	4) Click on add to cart button
  5) Click on view cart
  6) Click on make purchase button
  7) Redirect to out source payment site
  8) Inserting payment method
  9)  Notification of payment received
  10) Redirect back to app
  11) Pop up message that item has been ordered

alternate flow 1:

  5) Click on return to store
  6) Choosing additional item
  7) Click on add to cart
  8) Click on view cart
  9) Click on make purchase button
  10) Redirect to out source payment site
  11) Inserting payment method
  12)  Notification of payment received
  13) Redirect back to app
  14) Pop up message that item has been ordered
  
exception flow:

  1) if item is not in stock there will be an indication message
  2) if purchase was cancelled or declined, there will be an indication message


post conditions:

user will have an order of an item from the store




### Membership or donation payment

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



### Contact Support

description: the user will be able to send inquiry to the admin.

players: user

preconditions: the user have to be already registered and login.

Basic flow:

	1) login
	2) scroll down the screen
	3) press "contact us"
	4) fill your name and your email in the place desined for it.
  5) fill your messegein the place desined for it.
  6) press send.

alternate flow:
------
exception flow:
------

post conditions:
the messege will be sent to the admin.



### View Info 

description:The user can view details and information about the 'EGOZ' unit and the 'SAYERET HATZPHONIT' organization

players: User, Admin, data base

preconditions:Logged in 

Basic flow:

	1) click on menu
	2) menu shows up
	3) click on 'info'
	4) info shows up

alternate flow:--------

exception flow:--------


post conditions:The user see the information



### sign up or login.

description:
The user will have the ability to enter the app by signning up with user name and password.

players: user.

preconditions:
-to login: if the user already signed up.
-the user Will have to meet the registration conditions to signup.

Basic flow:
	1) open the app.
	2) insert username+password.
	3) press login.
	4)

alternate flow:
If the user was not registered, in the login page will be signup option.

exception flow:
if the user insert a wrong password/username, the app will inform the user and won't let him enter.

post conditions:
the user will get into the app.




### Manage Users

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



### change donation link

description: the admin would be able to change to link to the payment site

players: admin

preconditions: logged in as admin

Basic flow:
  1) click on menu
  2) menu shows up 
  3) click on admin setting
  4) admin settings show up
  5) enter link into change link input
  6) click save
  7) confirm window shows up
  8) click confirm 

alternate flow:
  8) click on cancle 
  9) original link is shown in the link input

exception flow:
  if the link that was put is invalid the link input turns red and a message appears

post conditions: the link to the payment site was changed


post-conditions: changed a users status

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

