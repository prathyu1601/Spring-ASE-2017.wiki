# **ASE LAB ASSIGNMENT-10**

***

**Name:** Prathyusha Pottabathula<br/>
**Class Id:** 75



***
**Question**
1. Create REST services for CRUD operation in MongoDB<br/>
2. Use this REST services and create Web Application which should have following features:
* User can signup and login
* After signup/login, in next page display all the users and details of user
* Provide options for update/delete user data
3. Deploy your application onto amazon instance and share the URL.

***

* The main aim of this application is to perform Insert/Delete/Update/Fetch operations of users using Mongo DB.

* Login page where admin logins to fetch members details from Mongo DB
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/1-1.JPG)

* Sign up page
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/RegisterPage1.JPG)

* If there are no entries in Mongo DB after Admin Login below screen is displayed
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/2-1.JPG)

* If new employee has to be inserted, we have to click on 'Click here to add new employee!!!!' which will be redirected to below page.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/3-1.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/3-2.JPG)

* Connection to Mongo DB is done to fetch user details, once the user is added successfully the data is stored in Mongo DB and the same is displayed in front-end as shown below.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/8.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/4-1.JPG)

* To update the details previously entered, user clicks on Update link which will be redirected to below page.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/5-1.JPG)

* Once the details are updated, we can observe the change in the updated values.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/6-1.JPG)


* If the user clicks on Delete link in user details page the respective user will be deleted.<br/>
Before Delete
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/4-1.JPG)
After Delete
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/7-1.JPG)

* The application is uploaded and deployed on the AWS instance
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-10/Documentation/Images/7.JPG)

**URL:** http://sample-env.mzmumm8fp8.us-west-2.elasticbeanstalk.com/

