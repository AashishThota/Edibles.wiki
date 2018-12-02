# **Third Increment Report**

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
In third Increment we have designed the user upload page where he can uplod his own recipe and the recipe is stored in firebase.

**Detail Design of Features:**

***

**Architecture Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/Architecture%20Diagram.png?raw=true)

**Class Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/ase%20project%20class%20diagram%20increment%203.jpg?raw=true)

**Sequence Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/ase%20project%20sequence%20diagram%203.jpg?raw=true)

**Use Case Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/us.PNG?raw=true)

**Testing:**

***

**Unit Test Cases:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/test.PNG?raw=true)


**Implementation:**

***

1. The user should login using his gmail, facebook or already registered details.

2. The user should be then able to capture the image using the implicit intent.

3. The captured image is sent to the IBM visual recognition API using api calls and response is retrieved in Json format

4. The Json response is parsed using Json Object and Json Array objects

5. The Name of the item is retrieved and then added to the list.

6. The list is dynamic and can be edited 

7. The list is then sent to an API where we get list of recipes as Response.

8. Displaying the recipes list to the user and upon selection of the recipe the recipe Id is taken and then details of that recipe is retrieved using an API.

9. In the Home Page the user is also provided with the upload option where in he can upload his own recipe which we are storing in the firebase. 

10. In upload page the user can select the ingredients from the list provided to him along with the quantity.

**Deployment:**

***

**Login Page:** 

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/login.PNG?raw=true)

**Home Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/Screenshot_20181202-154819.png?raw=true)

**Scan Page :**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/Scanpage.JPG?raw=true)

**List Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/Screenshot_20181202-161614.png?raw=true)


**Recipe List Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/recipe.PNG?raw=true)

**Main Recipe Page:** 

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/Screenshot_20181202-161320.png?raw=true)

**Upload Page:** 

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/uploadpage.PNG?raw=true)

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/finalupload.PNG?raw=true)

**Firebase Storage:** 

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/firebase.PNG?raw=true)

**Git Hub Link:** 

***
Git Hub Code Link : https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/tree/master/ASEProject

**Burndown Chart:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/burn.PNG?raw=true)

**Contribution:**
![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/contri.PNG?raw=true)

**Project Management:**

***

**Work Completed:**
* * Created Upload Page
* * Saved recipes to Database
* * Completed Recipe Page



**Responsibility & Time Taken**

* * Upload Page		-	Sumanth and Nikhil(1 day)
* * Firebase storage  		-	Aashish and Sai Teja(1 day)
* * UI Design			-	Sumanth and Nikhil(1 day)


