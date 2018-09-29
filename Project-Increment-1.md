**Team Members:**

***


**Name:** Aashish Thota

**Class Id:** 51

**Name:**  Sanka,Nikhil Shravan Krishna

**Class Id:** 45

**Name:** Sanakkayala,Sri Venkat Sumanth

**Class Id:** 44	

**Name:** Yerranagula,Venkata Sai Teja

**Class Id:** 58


**Increment 1:**

***


This Project Edibles is all about recognizing Food Ingredients using Image Processing and Machine Learning and asks the user to provide the list of ingredients available with him and then it displays the list of food recipes that the user can cook using those available items. In case if the user is short of items then the application suggests the user to get minimum quantity of items to prepare a food recipe. Apart from that User can also add a food recipe of his own to the application so that it may be useful to the other users.
In the first Increment, we have designed Welcome Page, Login Page, Register Page and Home Page.
The User should Login first to Use our application. He can even Login through his Gmail/Google Account or from his Facebook Account. If the User has no credentials to Login In then He can Register in our application Using Register Activity. After User has done with Registration and Login he is directed to the Home Activity Where he is provided with Three Options like Scan, Add Item and Add Recipe.
Existing Services/ REST API’s:

•	Facebook OAuth Api

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/fblogin.PNG?raw=true)

•	Google OAuth Api

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/googlesignin.PNG?raw=true)

•	Google Firebase

•	Android Studio framework

**Detail Design of Features:**

***

 **Architecture Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/Architecture%20Diagram.png?raw=true)

**Class Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/ase%20project%20class%20diagram.jpg?raw=true)

**Sequence Diagram:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/ase%20project%20sequence%20diagram.jpg?raw=true)


**Testing:**

***

**Unit Test Cases:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/table.PNG?raw=true)

**Implementation:**

***


1.	We first developed welcome page which displays our App logo with Name for 10s. We done this using new Handler().postDelayed method.

2.	Then we created Login page which has three types of login.
i)	Sign in through website credentials
ii)	Sign in through Google
iii)	Sign in through Facebook

3.	OAuth part is done using google and facebook API’s

4.	We also created Registration page where the user can give in his details .

5.	In Registration page we are validating some points that is, is password and confirm password same, does provided mail-id is valid etc.

6.	Then we are storing the details in Firebase.

7.	After User Logging in he is directed to home page where we provided two buttons, one for recognizing the food ingredients and other for add the ingredients to list .


**Deployment:**

***


**Welcome Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/welcome.png?raw=true)

**Login Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/loginp.png?raw=true)

**Fblogin:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/fblo.png?raw=true)

**Give Permissions:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/permission.png?raw=true)

**Home Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/home.png?raw=true)

**Registration Page:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/register.png?raw=true)

**Git Hub Link:**

[Source code](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/tree/master/ASEProject)


**BurnDown Chart:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/burndown.PNG?raw=true)

**ZenHub Issues:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/zenhub.PNG?raw=true)



**Project Management:**

***



1.	**Work Completed:**

  •	**Description**

    	Created Welcome Page

    	Login Page

    	Registration Page

    	Designed Home Page

 •	**Responsibility & Time Taken**
    
    	Login Page         –     Aashish Thota, Sumanth Sanakkayala(2 days)
    
    	Welcome Page       -  	 Sumanth Sanakkayala(2 hours)

    	Registration Page  -      Nikhil Sankha (2 days) 

    	Home Page          -     Sai Teja (1 day)  



**Contribution:**

![](https://github.com/AashishThota/CS5551_4MUSKETEERS_PROJECT/blob/master/New%20folder/contributors.PNG?raw=true)


2.	**Work To Be Completed:**

 •	**Description**

    	Work on Add List Part

    	Gather Data for Training the classifier

 •	**Responsibility**
   
    	Gather Data - Nikhil Sanka
   
    	Add List – Sai Teja

**References:**

***

[Firebase Storage](https://www.youtube.com/watch?v=tJVBXCNtUuk)

[Google OAuth](https://developers.google.com/identity/sign-in/android/sign-in)

[Facebook OAuth](https://developers.facebook.com/docs/facebook-login/android/)

**Video Link:**
[video](https://youtu.be/SOsrHkMyfts)