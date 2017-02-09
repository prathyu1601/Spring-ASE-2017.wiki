Class Id: 75 <br/>
    Name: Prathyusha Pottabathula 

***
**API's Used:**

**Social Login:** Oauth,Google API,Facebook API<br/>
**Mash Up:** Spotify Music API , Alchemy News API

**Languages/Software Used:**

WebStorm, HTML, CSS, JavaScript, Angular JS, AJAX, Bootstrap.

**Application Description:**

* The User can Login by giving UserName and Password
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/1.JPG)

**Oauth Social Logins**

* Apart from the above ways to validate user, he can also redirect to application using Social Logins such as Google and Facebook.

* To do so initially developer account is created for both facebook and google plus where a client_id and secret_key will be generated.

* This id's are appended in Google API and Facebook API URL which used in implementing social login.

* Also the redirect URL also has to be specified, which is the destination page that is redirected once the user is logged in successfully.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/2.JPG)

* In the Login Page on clicking Facebook button, the facebook login page will pop-up to the user where he has to enter email id and password for successful login.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/3.JPG)

**Mashup Application:**

* Once the user is logged in successfully he will be redirected to mashup page.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/4.JPG)

* The two API's that are used here to perform Mashup are Alchemy News API and Spotlight Music API.
* The application helps in creating music playlists from Spotify based on what is happening in the news that is extracted from Alchemy.
* In the home page search button the user enter few keywords of news they are interested in.
* This information is sent to the Alchemy API which checks the news articles that are related to these keywords and returns the titles to those articles.
* The news titles are then parsed and inserted into Spotify API that finds songs with titles that match to each and every word in the news titles.
* For example, if the users gives keyword 'heart' and click on Go button then this keyword is sent to Alchemy API to fetch all the headlines related it.
* The fetched headlines are displayed in the text-area as show below.
* The data is sent to Spotify API which reads every word in the headlines and returns the songs along with album name,artist etc. as shown below.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/5.JPG)

* To add these suggested songs into Spotify playlist then the user has to click on Create Spotify Playlist from suggested list button which will be redirected to Spotify login page.
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/6.JPG)

![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/7.JPG)

* UI using WireFrame Tool:
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/sociallogin.png)

![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab3/Documentation/Images/mashup.png)



