 **Second Increment Report**

**Team Members:**

**Name:** Aashish Thota

**Class Id:** 51

**Name:**  Sanka,Nikhil Shravan Krishna

**Class Id:** 45

**Name:** Sanakkayala,Sri Venkat Sumanth

**Class Id:** 44	

**Name:** Yerranagula,Venkata Sai Teja

**Class Id:** 58

This Project Edibles is all about recognizing Food Ingredients using Image Processing and Machine Learning and asks the user to provide the list of ingredients available with him and then it displays the list of food recipes that the user can cook using those available items. In case if the user is short of items then the application suggests the user to get minimum quantity of items to prepare a food recipe. Apart from that User can also add a food recipe of his own to the application so that it may be useful to the other users.
In the Second Increment, we have designed Scan Page, Add Items Page.
The User after Logging in scans a grocery item and then add the items to the list. User can also add the item by typing in the name. Then after the user is done with adding the items he is directed to the recipe page.







**Existing Services/ REST API’s:**

***

**IBM Watson Visual Recognition API :**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/Screenshot%20(85).png?raw=true)


**Recipe Nutrition Food API**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/Screenshot%20(103).png?raw=true)

**Detail Design of Features:**

***


**Architecture Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/Architecture%20Diagram.png?raw=true)


**Class Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/ase%20project%20class%20diagram%20(3).jpg?raw=true)



**Sequence Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/ase%20project%20sequence%20diagram%20(1).jpg?raw=true)


**Testing:**

***


**Unit Test Cases:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/unittest.PNG?raw=true)


**Implementation:**

***


* The user should login using his gmail, facebook or already registered details.
* The user should be then able to capture the image using the implicit intent.
* The captured image is sent to the IBM visual recognition API using api calls and response is retrieved in Json format
* The Json response is parsed using Json Object and Json Array objects
* The Name of the item is retrieved and then added to the list.
* The list is dynamic and can be edited 
* The list is then sent to an API where we get list of recipes as Response.
* Displaying the recipes list to the user and upon selection of the recipe the recipe Id is taken and then details of that recipe is retrieved using an API.


**Deployment:**

***

**Login Page: **

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/loginp.png?raw=true)

**Home Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/Homepage.JPG?raw=true)

**Scan Page :**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/Scanpage.JPG?raw=true)


**Recipe List Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/Screenshot_20181107-105250.png?raw=true)

**Main Recipe Page:** 

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/Screenshot_20181107-105257.png?raw=true)

**Git Hub Link: **

Git Hub Code Link : [code](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/tree/master/ASEProject)

**Project Management:**

***

**Work Completed:**

*** Description**
  * Created Scan Page
  * Add items Page
  * Added Image recognition Api
  * Add items to list



**Responsibility & Time Taken**

Scan Page          			 –      Sumanth Sanakkayala(2 days)
Add items Page    		  	-  	Sai Teja(1 day)

Recipe List Page   		        -       Nikhil Sanka (1 day)
Main Recipe Page			-	Aashish Thota(1 day)


**Contribution:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/photos/Screenshot%20(104).png?raw=true)

**Video Link:**

[video link](https://youtu.be/8-fjUs9GR_Q)


