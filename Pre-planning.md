# Use Case Templates
## Name: Make a payment for membership or donation

Brief Description: The user will have the possibility to make a payment that is linked to the organization. This payment will be registered as a donation or as a membership payment. 

players: Admin, User, Database, Payment method

preconditions: Log in successfully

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
8) pop up a message the donation received
9) save changes into Database

       

exception flow:


post-conditions:

## Name: manage users

description: the admin would be able to add a user, delete a user or change a user's information 

players: admin, database

preconditions: logged in as admin. 

Basic flow:
	1) click on menu
	2) menu pops up
	3) click on manage users
	4) manage users setting show up
	5) search for a user
	6) click the user
	7) user information shows up
	8) change the information
	9) save the changes into the database

alternate flow:
	alternate 1)
		8) delete / block a user
		9) update database
	alternate 2)
		5) click on add a user
		6) user information shows up 
		7) fill in user information
		8) click add to save the user to the database

exception flow:
	1)if the user already exists when trying to add a user alert the admin that the user is already in use
	2)if the user does not exist when deleting a user alert the admin that the user does not exist


post-conditions: changed a users status
