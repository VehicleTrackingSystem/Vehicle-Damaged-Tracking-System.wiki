![](https://i.hizliresim.com/Lb2LjZ.png)

ÇANKAYA UNIVERSITY

FACULTY OF ENGINEERING

COMPUTER ENGINEERING DEPARTMENT

CENG 408

Spring 2017-2018

Innovative System Design & Development II

PROJECT REPORT

AUTO DAMAGE TRACKING SYSTEM

Bengi DEMİRSAHAN

201211019

Tahsin KILIÇARSLAN

201211033

Mustafa DEMİRMAN

201211018

Advisor: ERDOĞAN DOĞDU

8/01/2018


Abstract

Nowadays people use internet and mobile application etc. to make their jobs easier and produce more efficient jobs. Especially, services run their business with using software. In order to be able to follow insurance claims better, services also use software to make their companies an institutional structure and to do business in a fast and traceable structure. Every phase of the process delivery phase of the vehicle, which is accepted as a service, is followed by software. Vehicle damage and repair using vehicle owners, company managers and insurance companies may have knowledge of vehicle condition determination with this service software. We decided to create a web-based and barcode reading system that provides them. This vehicle damage tracking system is a system that will benefit both the customer and the service and insurance companies with detailed vehicle repair and service connection. This system aims at avoiding unnecessary spare parts use, repairing the vehicle damage, reducing the time, saving and recording all the operations. This system will use the database system, barcode reading system and process tracking system via web portal.

Keywords: Auto, Damage Tracking, Repair Determining, Barcode


Özet

Günümüzde insanlar, işlerini kolaylaştırmak ve daha verimli işler ortaya çıkarmak için internet ve mobil application vb. kullanırlar. Özellikle servisler kullanılan yazılımlarla işlerini yürütmektedirler. Sigortalar hasar takibini daha iyi yapabilmek için, servisler de şirketlerini kurumsal bir yapıya kavuşturmak ve işlerini hızlı ve takip edilebilir bir yapıda yapabilmek adına yazılımlar kullanırlar. Servise kabul edilen aracın teslim edilme aşamasına kadar olan sürecin her safhası yazılımla takip edilir. Bu servis yazılımı, araç sahipleri, şirket yöneticileri ve sigorta şirketleri kullanarak aracın durum tespiti, araç hasarı ve onarımı hakkında bilgi sahibi olabilirler. Bunlardan yola çıkarak biz de bunları sağlayan bir web portalı ve barkod okuma sistemi oluşturmaya karar verdik. Bu araç hasar takip sistemi, detaylı araç onarımı ve servis bağlantısı ile hem müşteriye hem de servis ve sigorta şirketlerine fayda sağlayacak bir sistemdir. Bu sistem, gereksiz yedek parça kullanımından kaçınmayı, araç hasarı onarım sürecinden zaman kapsamında tasarruf elde etmeyi ve bütün işlemleri kayıt altına almayı amaçlar. Bu sistem, database sistemi, barcode okuma sistemi ve web portalı üzerinden süreç takip sistemini kullanacaktır.

1.	INTRODUCTION


This vehicle tracking system will be technologically beneficial to the user as well as to the insurance company and company of auto managers. The damage repair section will follow the damage to the vehicle and issue a barcode that the expertise system has entered via the database system with mobile devices. Thanks to this barcode, all the damage repair process of the vehicle is followed. The information contained in this bar code can be recorded in the company's database system and then the status of the vehicle and damage repair can be observed in other vehicle repair sections. 

The barcode which convey the information to database of the tracking system about car on a car provides accessibility for information about damaged or normal cars. This situation have many advantages in terms of customers, insurance companies and company of managers.



1.1	Problem Statement

There are any vehicle tracking system when the car is in repair. People who wants to follow status of their cars in repair, and the managers wants to follow their workers are how and when work about a car.


1.2	Solution Statement

As a solution to problems that we mentioned, Vehicle Tracking System Application’s aim is to make people can follow their car status when it is in repair. In addition to this, the user of this application is not just costumer. This application mainly aim that the workers of repair company and working insurance company working with this auto repair company.


1.3	Technologies Will Be Used
We use two platforms for How Much? project. One of them is mobile platform for users, other one is web platform just for admins. Therefore, several technologies will be used in the development process. 
For the mobile platform we will use technologies such as;
• Android Studio: The IDE that developed by Google, it will be using for Android Platform.
• Java Programming Language: The programming language that will be using for implementing classes.
• XML (Extensible Markup Language): The markup language that will using for the android components.
For the web platform we will use technologies such as;
• Microsoft Visual Studio: The IDE that developed by Microsoft, it will be using for the web platform.
• C# Programming Language: The programming language, that will be using for implementing web services.
• HTML (Hyper Text Markup Language): A scripting language that will be using for build web pages.
• CSS (Cascading Style Sheets): A language that will be using for style an HTML document.


For both platforms, we will use the technologies such as;
• MS SQL Management Studio: The database management tool that will be using for each user and all platforms will utilize.
• Web Services: Services that will be using for providing easier data transmission between platforms and database.
• SQL (Standard Query Language): The query language that will be using for manipulating database tables, entities and attributes.






2.	Literature Search

2.1	Literature Review

This vehicle tracking system will be technologically beneficial to the user as well as to the insurance company and company of auto managers. The damage repair section will follow the damage to the vehicle and issue a barcode that the expertise system has entered via the database system with mobile devices. Thanks to this barcode, all the damage repair process of the vehicle is followed. The information contained in this bar code can be recorded in the company's database system and then the status of the vehicle and damage repair can be observed in other vehicle repair sections. 

The barcode which convey the information to database of the tracking system about car on a car provides accessibility for information about damaged or normal cars. This situation have many advantages in terms of customers, insurance companies and company of managers. In this study, it is aimed to control to service or repair a car from customers, managers and insurance company owners by using a central database management system. This database system includes the part of vehicle to be repaired following. For example, this car is repaired on auto paint, when it is gone this part of the process of repair. Busch and Sterling explained [1] Computer-based techniques or systems for facilitating the inspection regarding a vehicle after realize the appearance concerning damage and issues including preceding repair and in accordance with guide the inspection, estimation, and repair of prescribe direct and  indirect damage are procured.

2.2	Tracking System Steps

The vehicle which has had an accident is barcoded when it  brought to the garage and its barcode serial number is entered to the system. For example, someone invent barcode. The purpose of barcode is that J. Ruppert and friends said [2] The portable barcode and ID tag reader  is comprised of a microprocessor coupled to a bar code reader, a communication port, an audible  feedback device , a touchscreen or light pen and display, a thermal printer  and a magnetic stripe card reader and a smart card reader.

		After the process of being barcoded, the vehicle's damage assessment is done and again the barcode serial number is entered to the system. To that serial number, the damage which the vehicle got is written and the parts of the vehicle to which the process of mend is going to be done is evaluated and determined. During this process, as the staff will be entering that information to the system, the customer can track the latest updates about his/her vehicle. Through just entering the barcode serial number to the web site or the mobile application. After the vehicle is mended the owner of the vehicle is informed and invited to be given the vehicle. A company uses automated vehicle tracking and service provision system.[3] An automated vehicle tracking and service provision system including a central controller, a local controller located in each vehicle, the central controller and the local controllers including wireless communication interface for communication of information between the central controller and the vehicle based on fuzzy logic algorithms decision making software. In a preferred embodiment, the local controller includes a processor, a global positioning systems (GPS) sensor coupled to the processor for providing vehicle location in terms of latitude and longitude, a memory coupled to the processor, a plurality of sensors coupled to the processor and adapted to provide information on a plurality of parameters related to the vehicle such as fuel level, collision status, brakes and such like, a user interface coupled to the processor for providing user input from input devices such as a credit card reader, smart card reader or keyboard, a wireless transceiver is coupled to the processor for communicating data from the processor to the central controller and for receiving data from the central controller, and a display.

		Provides for a voice or audio input/output interface coupled to the user interface for providing voice activation of the processor or voice transmission via the wireless transceiver to the central controller. M. Soles said [5] a damage detection and remediation system includes a sensing contrivance for detecting damage events cognate to a structure of interest.
		Another purpose of this system is that while the vehicle which has had an accident is being sold the second-hand buyer will be able to track the information of the vehicle through “Auto damage tracking system". Therefore, the people will able to buy vehicle in safety and they will not be founded.


2.3	Related Systems

Auto King is the biggest auto damage tracking system in Turkey. The biggest difference between this system and our system is to follow the workflow with the barcode system. We can look at what the car is doing by reading the barcode but we can not get instant information about what is done in the caring tool. This is our biggest difference. In the other part there is a great similarity and they have made a division of work like ours, that is to say they have allocated certain areas such as paint, repair and maintenance.

Yüce Yazılım is the same as the workflow from our system but they work with the appointment system. Damage detection is not done part to other part. It is divided into two parts, the vehicle is damaged and not visible. There is no barcode system. The difference between this system is that when the work is finished and the picture is uploaded at the beginning of the work.
3.	SOFTWARE REQUIREMENTS SPECIFICATION

3.1	Introduction

3.1.1.	Purpose

This document is prepared to describe a software application called Vehicle Damage Tracking System. By doing this project we target to support that people follow the automobile repairing. Thanks to this project, people who is customer can follow their car which is in repair. The purpose of this document are present the system's interfaces, software functionalities and requirements with detailed description. This document is prepared to address the concerns of stakeholders.


3.1.2.	Scope of Project

The main purpose of vehicle damage tracking system is that following the damage of cars which comes from damaging place from costumer. People who have an accident the cars, bring to our company and they can say, my car is in which place now. This system will suggest vehicle damage to the people according to when their cars repair. In addition to this, the workers of company, works of insurance company and people who have an accident. Thus, all people can see the status of repaired car. Many people don’t know status of their cars when it is in repair.




 We aim that people who are both workers and costumers track their vehicle with this system. This system provide convenience especially for workers. Because, Many repair car companies are not include damage tracking easily. Barcode system provide making tracking repair of cars.





3.1.3.	Glossary


Term 	Definition
User	Someone who wants to follow process of their repair car.

 SRS	Is software requirements specification
Stakeholders  	Owners of the project who is not a developer.
Admin	Person who configures and arranges everything for this system
Barcode	is included keeping the information of repaired vehicle from worker who is reading barcode and making repair 
Database
	Someone who wants to follow process of their repair car.
Tracking System	A system is that someone can ensure that the tasks assigned to your personnel and the vehicle tracking process are monitored via barcodes..




3.1.4.	Overview of the Document

The Overall Description part of this document mentions functionality of the Vehicle Damage Tracking System. It describes the informal requirements and is used to establish a context for the technical requirements specification in the next chapter.
The third chapter, Requirements Specification section, of this document is written primarily for the developers and describes in technical terms the details of the functionality of the tracking systems.


3.2	OVERALL DESCRIPTION

3.2.1.	System Environment

This system can be used by 3 different actors. If the costumer make a accident and come from our company, the officer should enter the information about the accident within barcode. If the costumer or workers of insurance company or manager of company wants to follow process of repair cars, they can use this application and learn the status of repair.

 ![](https://i.hizliresim.com/2JybBE.png)

Figure 1-Application Environment Use Case

3.3	Functional Requirements

3.3.1.	User Use Case

 Use Case:

•	Login to Website



Diagram :

![](https://i.hizliresim.com/z0gbX4.png)

Figure 2-Login Application Use Case



User Use Case: Login Application
Brief Description :User can login application thanks to taking barcode ID from officer. The user can follow status of the own car. 
Initial Step-By-Step Description:
	1.The user clicks the login button.
	2.The user enters barcode id.
	3.The user follows steps while the car is repaired by worker.
	
Exception Path:
	1.If the barcode id is not valid, the user will not enter the system.





Diagram:
 
![](https://i.hizliresim.com/9mROJ8.png)

Figure 3-Following Status of the Car

User Use Case: Following Status of the Car.
Brief Description: After the user enters barcode id, the user can follow repairing steps.
Initial Step-By-Step Description:
	1.The user clicks follow button.
	2. The user follows steps repairing steps.
Exception Path:
	1.If the worker does not enter the information of the car ,the user cannot see anything about car.



3.3.2.	User Use Case

•	Create User
•	Create barcode Id
•	Enter accident information
•	Calculate the payment
•	Send notice to user
Diagram:

 ![](https://i.hizliresim.com/XPy5O0.png)

Figure  4- Create User

Officer Use Case: Create User
Brief Description: After the damaged vehicle arrives, the officer creates a new user.
Initial Step-By-Step Description: 
	1. The officer enters the necessary credentials such as name, surname, car brand and  e-mail.
	2.The officer clicks the save button.











Diagram :

 ![](https://i.hizliresim.com/BLEklV.png)

Figure 5- Create Barcode ID

Officer Use Case: Create Barcode ID.
Brief Description: After the creating user, the officer creates a new barcode ID.
Initial Step-By-Step Description: 
	1.The damaged cars arrives  the repairing spot.
	2.The officer creates  a new barcode ID.
	3.The officer matches user and barcode ID.
	4. The officer gives barcode ID to user.
Exception Path:
	1.If the user does not contact with officer, the user will not have the barcode ID. 
	2.If the officer did not match user and barcode ID, the user can not see information.





Diagram: 

 ![](https://i.hizliresim.com/NZ37zQ.png)

Figure 6-Enter Accident Information

Officer Use Case: Enter Accident Information.
Brief Description: The officer enters damaged vehicle information but the worker should give to officer these information  for entering system.
Initial Step-By-Step Description: 
	1.The officer enters information about damage.
	2.The officer enters which piece of vehicle require to change.
Exception Path:
	1.If the worker did not give information about vehicle, the officer cannot enter information the system.
	2.If the officer did not enter information about vehicle, the user cannot see which piece of vehicle will change.




Diagram :

 
![](https://i.hizliresim.com/VrAboP.png)

Figure 7- Calculate The Payment

Brief Description: When car is ready, the officer have to calculate payment. The officer examines which piece of vehicle repaired. According the repairing, the officer calculates the payment.
Initial Step-By-Step Description: 
	1.The worker give information about repairing to officer.
	2.The officer calculate the payment.

Exception Path:
	1.The worker did not give information about repairing ,the officer cannot calculate payment and the officer cannot enter payment on application.






Diagram: 

 
![](https://i.hizliresim.com/MdXrN2.png)

Figure 8- Send Notice to User


Brief Description: When the payment was calculated by officer, the officer send notice to user on application.
Initial Step-By-Step Description: 
	1.The officer send notice to user on application.
	2.The user take information about own vehicle on application.
Exception Path:
	1.If the user does not look at application, the user cannot know any information about vehicle.








3.3.3.	Worker Use Case
Use Case:
•	Reading barcode
•	Enter status of damaged vehicle


Diagram:


 ![](https://i.hizliresim.com/z0gb89.png)

Figure 9- Reading Barcode

Brief Description: After the officer create a user and barcode ID, the worker reads barcode ID for entering information about damaged vehicle.

Initial Step-By-Step Description: 
	1.The worker reads barcode ID.	
	
Exception Path:
	1.If the officer did not create a user and barcode ID, the worker cannot read barcode.

Diagram: 

 ![](https://i.hizliresim.com/p6jL7q.png)

Figure 10- Enter Status of the damaged vehicle

Brief Description: The user wants to know status of the own vehicle. Therefore, the worker gives information about vehicle step-by-step.

Initial Step-By-Step Description: 
	1. The worker makes a review to know the damage on the car.
	2. After doing the review, the car goes into damage detection machines.
	3. After this part, the damage of the vehicle is determined.
	4. The worker give information to officer for entering the application.


Exception Path:
	1.If the detection machines gave  wrong data, the worker will give wrong information to officer.
	




Diagram: 

 ![](https://i.hizliresim.com/QVJ9kG.png)

Figure 11-Enter Estimated Remaining Time


Brief Description: The worker give estimated remaining time for finish but this time may not always be true.

Initial Step-By-Step Description: 

	1. After each part, the worker give estimated remaining time for finish.
Exception Path:

	1. This step is not used if the vehicle is not damaged too much.( If the vehicle can be delivered daily.)




Diagram: 

 ![](https://i.hizliresim.com/z0g9Rg.png)

Figure 12- Inform the Officer When the Car is Ready


Brief Description: The worker call to the officer when the vehicle is ready. Then, the officer send notice to user about vehicle on application.
Initial Step-By-Step Description: 
	1.After repairing, the worker informs to officer.
	2.The officer send message on application.
	3.The worker saves whole information about this vehicle.





3.4	Architecture Design

 

![](https://i.hizliresim.com/jyLmJg.png)




4.	SOFTWARE DESIGN DESCRIPTION

4.1	Introduction


4.1.1.	Purpose

This document is aiming to explain the design of the vehicle tracking system. This document will also explain how users will use the application while providing information about the design software. System architecture, database information, and user interface will be explained.




4.1.2.	Scope

This project aims that people who are both workers and costumers track their vehicle with this system. This system provide convenience especially for workers. Because, Many repair car companies are not include damage tracking easily. Barcode system provide making tracking repair of cars.









4.1.3.	Glossary


Term 	Definition
User	Someone who wants to follow process of their repair car.

Admin	Person who configures and arranges everything for this system
Barcode	is included keeping the information of repaired vehicle from worker who is reading barcode and making repair 
Database
	Someone who wants to follow process of their repair car.
Tracking System	A system is that someone can ensure that the tasks assigned to your personnel and the vehicle tracking process are monitored via barcodes..


4.1.4.	Overview of theDocument

The document has five parts. The first part explains the purpose of document. The second part includes the Architectural Design. The third part demonstrates information about database and it includes also database diagram. The fourth part of this document involves sequence diagrams and brief explanation about these diagrams. The last part of this document involves that user interface design for mobile interface. 

4.2	Web System Architecture
4.2.1.	Login Page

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

4.2.2.	Main Page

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

4.2.3.	Mobile System Architecture

4.2.4.	Main Page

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





4.2.5.	Profile Page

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
1-The user taps “Add” button.
2-The system redirect to Add Ad Page.
Name: Remove ()
	Argument: None
	Returns: None
	Pre-condition: Logged in to the system.
	Post-condition: An ad will be removed from user’s profile.
	Flow of Event:
1-	The user taps remove button on a comment.
2-	The system asks for approve.
3-	The user taps for remove.


4.2.6.	Status Page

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
1-The user taps the searching area.
2- The user types word/s for search.
3-The user taps search button.
               4-The system checks on database for word/s that entered.




4.3	Data Design

4.3.1.	Data Tables
4.3.2.	User Table

Attribute Name	Attribute Type	Attribute Size
UserID	Int	8
Name	nvarchar(50)	50
Surname	nvarchar(50)	50
Phone	nvarchar(50)	50
Email	nvarchar(50)	50
User Name	nvarchar(50)	50
Password	nvarchar(50)	50
NumOfRecords	Int	8
isActive	Bit	

4.3.3.	Admin Table

Attribute Name	Attribute Type	Attribute Size
AdminID	Int	8
User Name	nvarchar(50)	50
Password	nvarchar(50)	50
isActive	Bit	

4.3.4.	 Insurance Table

Attribute Name	Attribute Type	Attribute Size
InID	Int	8
User Name	nvarchar(50)	50
Password	nvarchar(50)	8
isActive	Bit	




4.3.5.	Auto Table

Attribute Name	Attribute Type	Attribute Size
AutoID	Int	8
WorkerPrice	money	
Comment	nvarchar(1500)	1500
PieceOfRepairPrice	money	
UserType	nvarchar(50)	50
isActive	Bit	

4.3.6.	Category of Repair Table

Attribute Name	Attribute Type	Attribute Size
CategoryID	Int	8
Name	nvarchar(50)	50
Description	nvarchar(150)	150
Time	Int	8
isActive	Bit	

4.4	Use Case Realizations

4.4.1.	Create User
As seen in the figure 1, user gives his/her name, surname, email, password, barcode ID and etc. After that, officer enters these information to  the system and  officer sends data to the database server. Database server verifies the credentials. If there is no same data, then database server sends back acknowledgement. If acknowledgement reaches the system, then officer creates new user.

![](https://i.hizliresim.com/XPymWO.png)
 
Figure 13:Create User

4.4.2.	Loginto Mobile Application

As seen in the figure 2, the user enters barcode ID or credentials in the mobile application interface, then mobile interface sends this information’s to the database server. If database server is connected to internet verification runs. After that if the entered information’s matches with the information in database, returns to the mobile interface. The user logs in to the mobile application.

![](https://i.hizliresim.com/vjmrYD.png)
 
Figure 14:Login to Mobile Application








4.4.3.	Add Information

As seen in the figure 3, officer can add information if logs in to the mobile application interface. User taps add new info button on main page. Then, user should upload an image, write a description about vehicle status. All these data go through the database server. Data are verified in database server and data records modified in database server. Then database server sends back acknowledgement. Finally, the new information added.

![](https://i.hizliresim.com/bBjm4Y.png)
 
Figure 15:Add information

4.4.4.	 Remove Information

 ![](https://i.hizliresim.com/jyLmYG.png)

Figure 16: Remove Information

As seen in the figure 4, officer enters barcode ID and user taps remove info button. Mobile application system sends the data about the information to be mark as deleted to the database server. If data are verified, database server modifies the records and send back acknowledges the mobile application interface. Finally, selected ad removed from user profile page.


4.4.5.	     Remaining Time
 
![](https://i.hizliresim.com/MdXmP6.png)

Figure 17:Remaining Time


As seen in the figure 5, the worker click "remaining time" button and the officer edit it. the workers enter the remaining time according to the repair stages but it is estimated remaining time. If data are verified, database server modifies the records and send back acknowledges the mobile application interface. Finally, we added remaining time.



4.4.6.	FollowingStatus of the Car

![](https://i.hizliresim.com/76Y5Ym.png)
 
Figure 18:Following Status of the Car

As seen in the figure 6, the user taps the "following status of the car" button then mobile interface sends this request to the database server If database server is connected to internet verification runs. After that, the information is sent to mobile interface by database.





4.4.7.	    Status of theDamaged Auto

 ![](https://i.hizliresim.com/dOomoL.png)

Figure 19: Status of the Damaged Vehicle

As seen in the figure 7, the worker makes a review to know the damage on the car. After the review, the car goes into damage detection machines and then the damage of the vehicle is determined. After that, the worker taps "for workers" button and enter status of the damaged vehicle. The request is goes to database from mobile interface. Data is verified on database. After the verification, the information goes to mobile interface.


4.4.8.	     Inform the Officer

![](https://i.hizliresim.com/Z9WmDA.png)
 
Figure 20 : Inform Officer
As seen in the figure 8, the worker should give information about the vehicle step by step. The worker taps "for workers" button and then the officer informs to officer. The officer enters information on mobile interface. The data goes to database. After the data verifying, data goes back mobile interface. Finally, the worker informed the officer.




4.5	User Interface Design

4.5.1.	 Overview of User Interface

The system admin will only be able to use web to configure the website and to deal with problems, see the status of cars. Users and guests will be able to use both mobile application and web application. 


4.6	 Web Screen Object andActions
4.6.1.	 Main Page Screen
 
![](https://i.hizliresim.com/nOkZ7l.png)

Figure 21:Main Page



4.6.2.	 Login Page Screen

![](https://i.hizliresim.com/A1EWmp.png)
 
Figure 22: Login Page












4.7	Mobile Application Screen Object andActions

4.7.1.	Main Page Screen
 
![](https://i.hizliresim.com/1J4qkp.png)

Figure23:Mobile Main Screen Page








4.7.2.	Mobile Register Page for Officer Screen


![](https://i.hizliresim.com/RnX2B6.png)

 
Figure 24: Register Page




5.	TEST PLAN

5.1	 Introduction

Version Control

Version No	Description of Changes	Date

1.0	First Version	October 23, 2017

Overview
In this test process, some input values that are given by user will be tested. It will be determined whether these are valid or not. 

Scope
This document includes test plan of this project. It gives you some information about test design specification and detailed test case.

Terminology

Acronym	Definition
LG	Login
AC	Add Costumer
PB	Print Barcode
RB	Reading Barcode
BC	Battery Consumption


5.2	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
Login (LG)

User will enter his/her name surname and password information. System will check whether a user exist in database of system or not. If user exists in this system, user can be entered. If user does not exists in this system, error message will be shown. User can enter invalid information. In this situation, user will see where is error with error message. Thus, system will react due to this situation.
Add Customer (AC)

User must register to system for using the system. It will provide by officer. Officer manage the information of users. Officer has to enter some information about costumer. The user interface has some validation rules. User cannot enter a name or surname that includes numbers or punctuations. User should enter his/her e-mail that supply e-mail address format. User has to enter all information about customer. If there is a empty section. System will react error message. Web services will detect the price of damaged vehicle with taking from insurance system database.
PrintBarcode (PB)

Officer must enter all information about customer and damaged vehicle. For tracking, officer has to print a barcode that include all information about costumer and his/her vehicle. If there is a empty section about information, system will give error message. 
Reading Barcode (RB)

Worker has to read a barcode on vehicle which include information about damaged vehicle. User must read the barcode truly.

5.3	FEATURES NOT TO BE TESTED

List all the features not to be tested and explain why?

5.4	ITEM PASS/FAIL CRITERIA

Test case is passed:

-If the user does not have any error massage

-If the user goes to next page successfully

Test case is failed:

-If the user has any error message

-If user does not go to next page successfully

Exit Criteria


•	100% of the test cases are executed

•	95% of the test cases passed

•	All High and Medium Priority test cases passed


5.5	REFERENCES

[1] 	SRS_V2, April, 2017

[2] 	SDD_V2,April,2017	
 
5.6	TEST DESIGN SPECIFICATIONS

Login (LG)

User enters his/her information to login system.

Test Cases

TC ID	Requirements	Priority	Scenario Description

LG.01	3.2.1	H	Enter a valid user name and password

LG.02	3.2.1	H	Enter a valid user name and blank password

LG.03	3.2.1	H	Enter a blank user name and valid password

LG.04	3.2.1	H	Enter a blank user name and blank password

LG.05	3.2.1	H	Enter a user name who does not exist in database

LG.06	3.2.1	H	Enter invalid information













Add User (AU)

User enters his/her car of information to add costumer the system.

Test Cases :

TC ID	Requirements	Priority	Scenario Description

AU.01	3.2.1	H	Add an user who is not already in db and has valid information

AU.02	3.2.1	H	Add an user who already exist and has valid information

AU.03	3.2.1	H	Enter e-mail address that is invalid and enter correct information for others

AU.04	3.2.1	H	Enter password that is invalid and enter correct information for others

AU.05	3.2.1	H	Enter a user name that is invalid and enter correct information for others

AU.06	3.2.1	H	Enter a plate of vehicle that is invalid

AU.07	3.2.1	H	Enter damaged car of status that is invalid and enter correct informaiton for others

Print Barcode(PB)

After register operation, user will take this suggestion.

Test Cases:

TC ID	Requirements	Priority	Scenario Description

PB.01	3.2.1	H	Correct user register is performed for printing barcode

PB.02	3.2.1	H	Correct user register is not performed for printing barcode



Read Barcode(RB)

After read barcode with mobile device, user will take this suggestion.


Test Cases:

TC ID	Requirements	Priority	Scenario Description

RB.01	3.2.1	H	Barcode reading is performed for shown information

RB.02	3.2.1	H	Barcode reading is not performed for shown information





5.7	Detailed Test Cases

LG.01

TC_ID	LG.01

Purpose	Enter a valid user name and password

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Add User test cases should pass

Setup	A user should be created.

Procedure		[A01] Go to login page.

		[A02] Enter a valid user name.

		[A03] Enter the valid password for this user

		[A04] Click on the “Giriş” button.

		[V01] Observe that the login is successful and the which type of user is entered the related to them of page is opened such as Worker Page,Officer Page or Customer Page.

Cleanup	Logout

Result	The user entered successfully.


LG.02

TC_ID	LG.02

Purpose	Enter a valid user name and password

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Add User test cases should pass

Setup	A user should be created.

Procedure		[A01] Go to login page.

		[A02] Enter a valid user name.

		[A03] Enter the blank password for this user

		[A04] Click on the “Giriş” button.

		[V01] Observe that the error message is shown on screen

Cleanup	Logout

Result	User could not login to the system



LG.03

TC_ID	LG.03

Purpose	Enter a valid user name and password

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Add User test cases should pass

Setup	A user should be created.

Procedure		[A01] Go to login page.

		[A02] Enter a blank user name.

		[A03] Enter the valid password for this user

		[A04] Click on the “Giriş” button.

		[V01] Observe that the error message is shown on screen

Cleanup	Logout

Result	User could not login to the system




LG.04

TC_ID	LG.04

Purpose	Enter a valid user name and password

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Add User test cases should pass

Setup	A user should be created.

Procedure		[A01] Go to login page.

		[A02] Enter a blank user name.

		[A03] Enter the blank password for this user

		[A04] Click on the “Giriş” button.

		[V01] Observe that the error message is shown on screen

Cleanup	Logout

Result	User could not login to the system





LG.05

TC_ID	LG.05

Purpose	Enter a valid user name and password

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Add User test cases should pass

Setup	A user should be created.

Procedure		[A01] Go to login page.

		[A02] Enter a user name.

		[A03] Enter the password for this user

		[A04] Click on the “Giriş” button.

		[V01] Observe that the error message is shown on screen

Cleanup	Logout

Result	User could not login to the system


LG.06

TC_ID	LG.06

Purpose	Enter a valid user name and password

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Add User test cases should pass

Setup	A user should be created.

Procedure		[A01] Go to login page.

		[A02] Enter a user name.

		[A03] Enter the password for this user

		[A04] Click on the “Giriş” button.

		[V01] Observe that the error message is shown on screen

Cleanup	Logout

Result	User could not login to the system




AU.01

TC_ID	AU.01

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	3 Minutes

Dependency	User should open the system

Setup	-
Procedure		[A01] Go to add user page.

		[A02] Enter user information.

		[A03] Click the “Kayıt Et” button

		[V01] Observe that the add new user to the system

Result	New user was added to the system


AU.02

TC_ID	AU.02

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	User should open the system

Setup	-

Procedure		[A01] Go to add user page.

		[A02] Enter user information.

		[A03] Click the “Kayıt Et” button

		[V01] Observe that the error message is shown on screen

Result	User could not be registered to the system






AU.03

TC_ID	AU.03

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	User should open the system

Setup	-

Procedure		[A01] Go to add user page.

		[A02] Enter e-mail address that is invalid and enter correct information for others.

		[A03] Click the “Kayıt Et” button

		[V01] Observe that the error message is shown on screen

Result	User could not be registered to the system

AU.04

TC_ID	AU.04

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	User should open the system

Setup	-

Procedure		[A01] Go to add user page.

		[A02] Enter password that is invalid and enter correct information for others.

		[A03] Click the “Kayıt Et” button

		[V01] Observe that the error message is shown on screen

Result	User could not be registered to the system

AU.05

TC_ID	AU.05

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	User should open the system

Setup	-

Procedure		[A01] Go to add user page.

		[A02] Enter user name that is invalid and enter correct information for others.

		[A03] Click the “Kayıt Et” button

		[V01] Observe that the error message is shown on screen

Result	User could not be registered to the system

AU.06

TC_ID	AU.06

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	User should open the system

Setup	-

Procedure		[A01] Go to add user page.

		[A02] Enter user’s car of plate that is invalid and enter correct information for others.

		[A03] Click the “Kayıt Et” button

		[V01] Observe that the error message is shown on screen

Result	User could not be registered to the system
AU.07

TC_ID	AU.07

Purpose	Add user to the system

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	User should open the system

Setup	-

Procedure		[A01] Go to add user page.

		[A02] Enter damaged status of vehicle that is invalid and enter correct information for others.
		[A03] Click the “Kayıt Et” button


		[V01] Observe that the error message is shown on screen
Result	User could not be registered to the system

PB.01

TC_ID	PB.01

Purpose	Take a barcode of information about damaged vehicle
Requirements	3.2.1
Priority	High.
Estimated Time Needed	1 Minutes
Dependency	Login and Add user test cases should pass
Setup	-
Procedure		[A01] Go to add page.

		[A02] Click on the “BarkodYazdır” button

		[V01] Observe that correct user register is performed for printing barcode

Result	User took the barcode
PB.02

TC_ID	PB.02

Purpose	Take a barcode of information about damaged vehicle

Requirements	3.2.1


Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Login and Add user test cases should pass

Setup	-

Procedure		[A01] Go to add page.

		[A02] Click on the “BarkodYazdır” button

		[V01] Observe that correct user register is performed for printing barcode

Result	User could not took the barcode

RB.01

TC_ID	RB.01

Purpose	Read a barcode of information about damaged vehicle

Requirements	3.2.1

Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Login and Add user test cases should pass

Setup	-

Procedure		[A01] Go to worker page.

		[A02] Click on the “BarkodOku” button

		[V01] Observe that barcode reading is performed for shown information

Result	User read the barcode

RB.02

TC_ID	RB.02

Purpose	Read a barcode of information about damaged vehicle

Requirements	3.2.1


Priority	High.

Estimated Time Needed	1 Minutes

Dependency	Login and Add user test cases should pass

Setup	-

Procedure		[A01] Go to worker page.

		[A02] Click on the “Barkod Oku” button

		[V01] Observe that barcode reading is performed for shown information

Result	User could not read the barcode










REFERENCES
[1] James L. Busch, Michael E. Sterling, Method and system for facilitating vehicle inspection to detect previous damage and repairs ", pp. 1, 2002.

[2] Jonathon Paul Ruppert, "PORTABLE RF ID TAG AND BARCODE", 2017.
[3] Alexander M.Soles, Matthew R. Walsh, Eric B. Scott, “Vehicledamage detection system ”,2014
[4]  Frank E. Bunn, "Automated vehicle tracking and service provision system", 2017.
[5] P. Özer, "DOKU TAKİBİ", 2010.
[6]Android Cookbook: Problems and Solutions for Android Developers Ian F. Darwin "O'Reilly Media, Inc.", 10 May 2017 p.222

[7] Read and Write Data on Android | Firebase Realtime Database | Firebase. (n.d). Retrieved January 16, 2018, from https://firebase.google.com/docs/database/android/read-and-write?authuser=0
[8] Android Navigation Drawer Example Tutorial. (2016,July,23).Retrieved January 16,2018, from https://www.journaldev.com/9958/android-navigation-drawer-example-tutoria

 [9] Net, J.(n.d). Retrieved January 16, 2018,from http://javaci.net/android-studio-ile-android-uygulama-gelistirme-egitimi/#introduction-into-development-of-android-applications
