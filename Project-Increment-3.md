Third Increment Report

Team Members:
Name: Aashish Thota
Class Id: 51
Name:  Sanka,Nikhil Shravan Krishna
Class Id: 45
Name: Sanakkayala,Sri Venkat Sumanth
Class Id: 44	
Name: Yerranagula,Venkata Sai Teja
Class Id: 58
This Project Edibles is all about recognizing Food Ingredients using Image Processing and Machine Learning and asks the user to provide the list of ingredients available with him and then it displays the list of food recipes that the user can cook using those available items. In case if the user is short of items then the application suggests the user to get minimum quantity of items to prepare a food recipe. Apart from that User can also add a food recipe of his own to the application so that it may be useful to the other users.
In third Increment we have designed the user upload page where he can uplod his own recipe and the recipe is stored in firebase.

Detail Design of Features:
Architecture Diagram:


Class Diagram:
Sequence Diagram:
Use Case Diagram:
Testing:
Unit Test Cases:

S.NO
Test Case
Expected Output
Result
1.
Image Scanner
User should be able to capture the image using the camera
Pass


2.
Classify the Image
The captured image should be classified using api
Pass


3.
Add item to List
Retrieved details from the api should be added to the list .
Pass


4.
Changes in List
Changes in the list should be made such as adding the item and deleting the item
Pass



5.
Manual Entry
User should also be able to enter the item name manually and should be able to add it to the list.
Pass
6.
Recipes list
According to the ingredients provided by the user list of recipes should get displayed
Pass
7.
Upload Recipe
The user should be able to upload this own recipe successfully.
Pass

Implementation:
The user should login using his gmail, facebook or already registered details.
The user should be then able to capture the image using the implicit intent.
The captured image is sent to the IBM visual recognition API using api calls and response is retrieved in Json format
The Json response is parsed using Json Object and Json Array objects
The Name of the item is retrieved and then added to the list.
The list is dynamic and can be edited 
The list is then sent to an API where we get list of recipes as Response.
Displaying the recipes list to the user and upon selection of the recipe the recipe Id is taken and then details of that recipe is retrieved using an API.
In the Home Page the user is also provided with the upload option where in he can upload his own recipe which we are storing in the firebase. 
In upload page the user can select the ingredients from the list provided to him along with the quantity.

Deployment:
Login Page: 

Home Page:
Scan Page :

Capture Image:

Result :

List Page:



Recipe List Page:

Main Recipe Page: 


Upload Page: 












Firebase Storage: 


Git Hub Link: 
Git Hub Code Link : https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/tree/master/ASEProject
Git Hub Wiki Link :


Project Management:
Work Completed:
Description
Created Upload Page
Saved recipes to Database
Completed Recipe Page



Responsibility & Time Taken
Upload Page		-	Sumanth and Nikhil(1 day)
Firebase storage  		-	Aashish and Sai Teja(1 day)
UI Design			-	Sumanth and Nikhil(1 day)


