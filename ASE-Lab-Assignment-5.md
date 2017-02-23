**Android Application - Image Population and Custom Marker**

***

Class Id : 75<br/>
Name : Prathyusha Pottabathula

***
* In this Lab our aim is to develop a android application that contains Signup page with basic details such as First name, Last name, Image, Address etc.Image should be populated by using Camera or Gallery.Address should be populated using Location Manager. After Signup the home page should have a Map with Custom Marker i.e image from Signup form at current location.

<u>**Software's/API Used**</u><br/>
Android Studio,Google Maps API
<br/>

<u>**WireFrames**</u><br/>
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/login.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/Registration.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/home.JPG)

* In the Login page the user can Login by giving Email-id and Password.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/LoginEmail.JPG)

* If the user doesn't have account then he has to click on 'NOT REGISTERED?SIGN UP!' link, which will be redirected to registration page. In the registration page the user can upload image from Camera/Library and he has to enter all the details such as Name,Email,Password,Address. If the user clicks on profile icon then the options Take Photo/Choose from Library options will be given to user.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/lab5-2.JPG) 
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/lab5-1.JPG)
* If the user selects Take Photo then he can capture image using Camera as show below and the same will be stored in Local Storage also.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/lab5-3.JPG)

* Once Image is selected either by using Camera/Gallery, then all the details such as Name,Email,Password and Address has to be entered before clicking on 'Submit'. The Address field is either auto-filled (if GPS is on) or any manual address can be selected. Once Sign Up button is clicked then it will be redirected to Home page that contain Google Map with Marked location as the Address selected in Signup page. Also at the marker the image that is selected during registration will be displayed as shown below.

![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-5/Documentation/Images/home1.png)







