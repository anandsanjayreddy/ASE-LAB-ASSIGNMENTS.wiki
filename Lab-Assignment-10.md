## 1.Create REST services for CRUD operatio in MongoDB
## 2.Use this REST	services and create Web	Application which should have following	features:
## •User can sign up or login
## •After signup/login, in	next page display all the users	and details of user
## •Provide options for update or delete

**ANSWER**

--> Registration Page where user can enter his/her first name, second name, email-ID, Password.
![REGISTER](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/register.JPG)

--> Filled Registration page where user has given his/her details.
![REGISTER DETAILS](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/register%20details.JPG)

--> The details entered by user is reflected in MongoDB.
![IMAGE](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/1.JPG)

--> Similarly, if user enters different details many times, MongoDB will appear like this:
![DETAILS](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/123.JPG)

--> Now, if user clicks on Login, User will be navigated to the CRUD Page.
![LOGIN](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/login.JPG)

--> User can see all the details present in the MongoDB if he clicks on 'View Your Details' button.
![VIEW DETAILS](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/view%20details.JPG)

--> If user wants to delete a single entry from MongoDB, User can choose the ID corresponding to that entry in MongoDB.
![DELETE](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/delete.JPG)

--> Successfully Deleted message.
![DELETE MSG](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/delet%20msg.JPG)

--> Now, user will be able to see that entry deleted from MongoDB. Now there are only 2 entries. The 3rd entry has been deleted by the user.
![AFTER DELETION](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/after%20deletion.JPG)

--> Update can be done by mentioning the corresponding ID. Here, I have changed the email ID and Last name.
![UPDATE](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/update%20details.JPG)

--> Successfully registered after update operation.
![MSG](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/update%20msg.JPG)

--> Update reflected in MongoDB.
![AFTER UPDATE](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/after%20update.JPG)

--> Update reflected in CRUD page after user clicks on 'View your Details'.
![AFTER UPDATE 1](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/2.JPG)

## 3.Deploy your application on to Amazon instance and share URL

**ANSWER**
--> AWS Result.
![AWS REPORT](https://github.com/anandsanjayreddy/ASE-LAB-ASSIGNMENTS/blob/master/LAB%2010/DOCUMENTATION/aws%20final%20report.JPG)


**## --> AWS Link:** https://us-west-2.console.aws.amazon.com/elasticbeanstalk/home?region=us-west-2#/environment/dashboard?applicationName=lab10&environmentId=e-7s5wm3ccgy

**## --> Environment ID:**e-7s5wm3ccgy,**##  URL:** Sample-env-3.emid5cm2zm.us-west-2.elasticbeanstalk.com 
