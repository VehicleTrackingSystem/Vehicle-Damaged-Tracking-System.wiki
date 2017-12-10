ÇANKAYA UNIVERSITY

![](https://i.hizliresim.com/d7rqar.png)

FACULTY OF ENGINEERING
COMPUTER ENGINEERING DEPARTMENT

Test Plan, Test Design Specifications and Test Cases
Version 1

CENG 408
Innovative System Design and Development II
Vehicle Damage Tracking System

Bengi Demirsahan

201211019

Mustafa Demirman

201211018

Tahsin Kılınçarslan

201211033


Advisor: Erdoğan DOĞDU
 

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


FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
Login (LG)
User will enter his/her name surname and password information. System will check whether a user exist in database of system or not. If user exists in this system, user can be entered. If user does not exists in this system, error message will be shown. User can enter invalid information. In this situation, user will see where is error with error message. Thus, system will react due to this situation.
Add Customer (AC)
User must register to system for using the system. It will provide by officer. Officer manage the information of users. Officer has to enter some information about costumer. The user interface has some validation rules. User cannot enter a name or surname that includes numbers or punctuations. User should enter his/her e-mail that supply e-mail address format. User has to enter all information about customer. If there is a empty section. System will react error message. Web services will detect the price of damaged vehicle with taking from insurance system database.
PrintBarcode (PB)
Officer must enter all information about customer and damaged vehicle. For tracking, officer has to print a barcode that include all information about costumer and his/her vehicle. If there is a empty section about information, system will give error message. 
Reading Barcode (RB)
Worker has to read a barcode on vehicle which include information about damaged vehicle. User must read the barcode truly.

FEATURES NOT TO BE TESTED
List all the features not to be tested and explain why?

ITEM PASS/FAIL CRITERIA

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

REFERENCES

[1] 	SRS_V2, April, 2017

[2] 	SDD_V2,April,2017
	 
TEST DESIGN SPECIFICATIONS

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





Detailed Test Cases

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


