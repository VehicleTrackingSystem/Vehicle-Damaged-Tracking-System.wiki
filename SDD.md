 
ÇANKAYA UNIVERSITY
FACULTY OF ENGINEERING
COMPUTER ENGINEERING DEPARTMENT

CENG 408

![](https://i.hizliresim.com/d7rqar.png)

Spring 2016-2017


Innovative System Design & Development II



Software Design Description



VEHICLE DAMAGE TRACKING SYSTEM

Bengi DEMİRSAHAN

201211019

Mustafa DEMİRMAN

201211018

Tahsin KILIÇARSLAN

201211033





Advisor: ERDOĞAN DOĞDU






1.	Software Design Description

1.1	Introduction

1.1.1	Purpose

This document is aiming to explain the design of the vehicle tracking system. This document will also explain how users will use the application while providing information about the design software. System architecture, database information, and user interface will be explained.

1.1.2	Scope

This project aims that people who are both workers and costumers track their vehicle with this system. This system provide convenience especially for workers. Because, Many repair car companies are not include damage tracking easily. Barcode system provide making tracking repair of cars.

1.1.3	Glossary


Term 	        Definition
User	        Someone who wants to follow process of their repair car.

Admin	        Person who configures and arranges everything for this system
Barcode	        is included keeping the information of repaired vehicle from worker who is reading barcode and making repair 

Database	Someone who wants to follow process of their repair car.

Tracking System	A system is that someone can ensure that the tasks assigned to your personnel and the vehicle tracking process are monitored via barcodes..

1.1.4	Overview of theDocument

The document has five parts. The first part explains the purpose of document. The second part includes the Architectural Design. The third part demonstrates information about database and it includes also database diagram. The fourth part of this document involves sequence diagrams and brief explanation about these diagrams. The last part of this document involves that user interface design for mobile interface. 

1.2	Architecture Design
1.2.1	Web System Architecture
1.2.1.1	Login Page

Name: Login Page
Type: Web Page
Description: This page is for admins to login and access to the system.
Attributes: None
Resources: None
Operations:
	Name: Login ()
	Arguments: None
	Returns: None
	Pre-condition: Registered in the database
	Post-condition: Access to the system

Flow of Event
1-	The admin enters username and password.
2-	The admin taps the “Login” button.
3-	Verification of username and password done between system and database.
4-	If verified, redirects to the admin page.

1.2.1.2 Main Page

Name: Main Page
Type: Web Page
Description: This page is a page reached by the administrators. The records of the vehicles are made on this page. According to the records, the customer is directed to the vehicle page. On this page, the status of the vehicle is also recorded in the database.
Attributes: None
Returns: None
Operations:
	Name: Add ()
	Arguments:Status
	Returns: Transaction to be made
	Pre-condition: Logged in to the site
	Post-condition: A new category will be added to the system
	Flow of Event:

1. The manager enters the vehicle tracking system.
2.Press the Add car button.
3. The administrator creates the vehicle information and damage records and records which part is to be processed.
4. It saves this information.
5.This information registers in the database.
6. On the last screen all the categories are sorted and displayed.


	Name: Add People ()
	Arguments: None
	Returns: None
	Pre-condition: Logged to the site
	Post-condition: A category removed from the system.
	Flow of Event:
1.	The admin taps to the “Edit” button.
2.	The admin taps to the “ADD” button.
4.	The admin taps add symbol.
5.	System asks admin for approve.
6.	Category added from database.

Name: ADD()
	Arguments: None
	Returns: None
	Pre-condition: Logged to the site
	Post-condition: A category removed from the system.
	

Flow of Event:
1.	The admin taps to the “Users” section from menu bar.
2.	The admin taps to the “ADD” section from “Users”.
3.	The admin taps ADD button for a user.
4.	Choose category
5.	The user add from the system.

1.1.2	Mobile System Architecture

1.2.2.1 Main Page

Name: Main Page
Type: Mobile Application
Description: This page is the main page which both users and guests will see ads. There are navigation drawer, one add button for add ad, one search button for search, one search area for writing searching words, and number of ads. Navigation drawer will slide through the right when tap on it. It also has own sections which are main page, categories, info, and contact us. (also profile page, notifications, and sign out extra in user case.) 
Attributes: None
Resources: None
Operations:
	Name: Search ()
	Argument: None
	Returns: Ad list for searching word/s.
	Pre-condition: None
	Post-condition: Shows the ads for searching word/s if there is/are a match/es
	Flow of Event:
1-	The user taps the searching area.
		2-   The user types word/s for search.
3-	The user taps search button.
4-	The system checks on database for word/s that entered.
5-	The system shows ads if there is/are a match/es.

Name: Add ()
Argument: None
Returns: None
 Pre-condition: Logged in to the system
Post-condition: Add ad under attached category.
Flow of Event:
1-	The user taps the add button.
2-	Redirects the add ad page.

Name: NavigationDrawer ()
Argument: None
Returns: Choice of the user
Pre-condition: Connected to the system
Post-condition: Redirect a page according to user choice.
Flow of Event:
1-	The user taps navigation drawer icon.
2-	Navigation drawer slides to the right.
3-	The user taps a section.
4-	The system redirects a page according to user’s choice.




1.2.2.2 Profile Page

Name: Profile Page
Type: Mobile Application
Description: This page has information about user and his/her ads. There is one button for add ads, there are user’s ads with an image of it, description and a remove button on each of it. There is also navigation drawer icon.
Attributes: None
Returns: None
Operations:
Name: Add ()
	Argument: None
	Returns: None
	Pre-condition: Logged in to the system.
	Post-condition: None
	Flow of Event:
1-	The user taps “Add” button.
2-	The system redirect to Add Ad Page.
Name: Remove ()
	Argument: None
	Returns: None
	Pre-condition: Logged in to the system.
	Post-condition: An ad will be removed from user’s profile.
	Flow of Event:
1-	The user taps remove button on a comment.
2-	The system asks for approve.
3-	The user taps for remove.
1.2.2.3 Status Page

Name: Status Page
Type: Mobile Application
Description: This page has access to users and company owners. Users follow the status of their vehicles from this system and look at what they are doing. Still pictures of vehicle repair are added to this site because it is possible for the customer to see the status of the vehicles in writing and with pictures.
Attributes: None
Resources: None
Operations:
Name: Search ()
	Argument: None
	Returns: Car status
	Pre-condition: None
Pre-requisite: Vehicle owner entering vehicle information from this page
	Flow of Event:
1-	The user taps the searching area.
2-   The user types word/s for search.
3-	The user taps search button.
4-	The system checks on database for word/s that entered.
5-	The system shows ads if there is/are a match/es





1. 3 Data Design

1.3.1	Data Tables
1.3.1.1 User Table

Attribute Name	Attribute Type	Attribute Size
UserID	  Int	                   8
Name	       nvarchar(50)        50
Surname	       nvarchar(50)        50
Phone	       nvarchar(50)        50
Email	       nvarchar(50)        50
User Name      nvarchar(50)	   50
Password       nvarchar(50)	   50
NumOfRecords	Int	           8
isActive	Bit	

1.3.1.2 Admin Table

Attribute Name	Attribute Type	Attribute Size
AdminID	Int	8
User Name	nvarchar(50)	50
Password	nvarchar(50)	50
isActive	Bit	

1.3.1.3 Insurance Table

Attribute Name	Attribute Type	Attribute Size
InID	Int	8
User Name	nvarchar(50)	50
Password	nvarchar(50)	8
isActive	Bit	


1.3.1.4 Auto Table

Attribute Name	Attribute Type	Attribute Size
AutoID	Int	8
WorkerPrice	money	
Comment	nvarchar(1500)	1500
PieceOfRepairPrice	money	
UserType	nvarchar(50)	50
isActive	Bit	

1.3.1.5  Category of Repair Table

Attribute Name	Attribute Type	Attribute Size
CategoryID	Int	8
Name	nvarchar(50)	50
Description	nvarchar(150)	150
Time	Int	8
isActive	Bit	










1.4. Use Case Realizations

1.4.1. Create User

As seen in the figure 1, user gives his/her name, surname, email, password, barcode ID and etc. After that, officer enters these information to  the system and  officer sends data to the database server. Database server verifies the credentials. If there is no same data, then database server sends back acknowledgement. If acknowledgement reaches the system, then officer creates new user. 

![](https://i.hizliresim.com/AyV02v.png)

Figure 1:Create User

1.4.2 Loginto Mobile Application

As seen in the figure 2, the user enters barcode ID or credentials in the mobile application interface, then mobile interface sends this information’s to the database server. If database server is connected to internet verification runs. After that if the entered information’s matches with the information in database, returns to the mobile interface. The user logs in to the mobile application.

![](https://i.hizliresim.com/LOMYdZ.png)

Figure 2:Login to Mobile Application


1.4.3 Add Information

As seen in the figure 3, officer can add information if logs in to the mobile application interface. User taps add new info button on main page. Then, user should upload an image, write a description about vehicle status. All these data go through the database server. Data are verified in database server and data records modified in database server. Then database server sends back acknowledgement. Finally, the new information added.
 
![](https://i.hizliresim.com/WGz6r4.png)

Figure 3:Add information

1.4.4 Remove Information

![](https://i.hizliresim.com/jQMvYW.png)
 
Figure 4: Remove Information

As seen in the figure 4, officer enters barcode ID and user taps remove info button. Mobile application system sends the data about the information to be mark as deleted to the database server. If data are verified, database server modifies the records and send back acknowledges the mobile application interface. Finally, selected ad removed from user profile page.




1.4.5	Remaining Time
 
![](https://i.hizliresim.com/qJ0m2Z.png)

Figure 5:Remaining Time


As seen in the figure 5, the worker click "remaining time" button and the officer edit it. the workers enter the remaining time according to the repair stages but it is estimated remaining time. If data are verified, database server modifies the records and send back acknowledges the mobile application interface. Finally, we added remaining time.



1.4.6	FollowingStatus of the Car

![](https://i.hizliresim.com/Gy7ppb.png)
 
Figure 6:Following Status of the Car

As seen in the figure 6, the user taps the "following status of the car" button then mobile interface sends this request to the database server If database server is connected to internet verification runs. After that, the information is sent to mobile interface by database.











1.4.7	Status of theDamaged Auto

![](https://i.hizliresim.com/Dy18OO.png)

Figure 7: Status of the Damaged Vehicle

As seen in the figure 7, the worker makes a review to know the damage on the car. After the review, the car goes into damage detection machines and then the damage of the vehicle is determined. After that, the worker taps "for workers" button and enter status of the damaged vehicle. The request is goes to database from mobile interface. Data is verified on database. After the verification, the information goes to mobile interface.


1.4.8	InformtheOfficer

![](https://i.hizliresim.com/7yJVB5.png)
 
Figure 8: Inform Officer
As seen in the figure 8, the worker should give information about the vehicle step by step. The worker taps "for workers" button and then the officer informs to officer. The officer enters information on mobile interface. The data goes to database. After the data verifying, data goes back mobile interface. Finally, the worker informed the officer.










1.5	User Interface Design

1.5.1 Overview of User Interface

The system admin will only be able to use web to configure the website and to deal with problems, see the status of cars. Users and guests will be able to use both mobile application and web application. 


1.5.2 Web Screen Object andActions
1.5.2.1 Main Page Screen
 
![](https://i.hizliresim.com/Qp54yZ.png)

Figure 9:Main Page








1.5.2.2 Login Page Screen

![](https://i.hizliresim.com/JO97WQ.png)
 
Figure 10: Login Page












1.5.3 Mobile Application Screen Object andActions
1.5.3.1 Main Page Screen

![](https://i.hizliresim.com/8NO9X7.png) 

Figure11:Mobile Main Screen Page
















1.5.3.2 Mobile Register Page for Officer Screen

![](https://i.hizliresim.com/V3OgBZ.png)

Figure 12: Register Page






