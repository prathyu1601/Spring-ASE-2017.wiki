Name: Prathyusha Pottabathula<br/>
Class Id: 75

***
<u>**Question**</u><br/>
Using Node.js Express Framework, complete the following tasks.
1. Create a Private REST service that is Mashup of at least two public REST services. 
2. Use this private web service in your web/mobile/hybrid application
3. Try to use a different web service and create some good use case 
4. Application should have good UI/UX. 

***


**<u>API's Used:</u>**<br/>
The API's which are used for Mash up are Spofity API and Alchemy Data News API.<br/>
Alchemy News API: Highly targeted search, trend analysis and historical access to news and blog content.<br/> 
Spotify API: This API is used to fetch data from the Spotify music catalog and manage user’s playlists and saved music.

**<u>Softwares/Tools Used</u>**<br/>
Webstorm, Angular JS, Node JS, HTML, CSS, Bootstrap

* Login Page
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/1.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/2.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/3.JPG)

* Home Page
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/4.JPG)

The two API's that are used here to perform Mashup are **_Alchemy News API_** and **_Spotlight Music API_**.This application helps in creating music playlists from Spotify based on what is happening in the news that is extracted from Alchemy.
In the home page search button the user enter few keywords of news they are interested in. This information is sent to the Alchemy API which checks the news articles that are related to these keywords and returns the titles to those articles. The news titles are then parsed and inserted into Spotify API that finds songs with titles that match to each and every word in the news titles.

The below is the API URL to which the keyword is parsed and the top news is fetched.

https://gateway-a.watsonplatform.net/calls/data/GetNews?outputMode=json&start=now-1d&end=now&count=5&q.enriched.url.enrichedTitle.keywords.keyword.text=searchkey&return=enriched.url.url,enriched.url.title&apikey=secretkey (secretkey: client_id ; searchkey: keyword entered in search)

![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/5.JPG)

* Spotify API
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/6.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/7.JPG)
![](https://github.com/prathyu1601/Spring-ASE-2017/blob/master/Lab-9/Documentation/Images/Spotify%20JSON%20Parser2.jpg)




