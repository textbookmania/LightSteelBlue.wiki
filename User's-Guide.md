##Getting Started
####Applications
LightSteelBlue currently runs a list of Information and Computer Science textbooks for the University of Hawaii at Manoa.

####Installation
LightSteelBlue simply needs to be downloaded from [here](https://github.com/textbookmania/LightSteelBlue).  
It is recommended to download the ZIP.  

####Deploying
LightSteelBlue can be deployed from the project folder.  
Navigate to the downloaded folder. Go into the app directory.  
From the app directory, run:  
```
meteor deploy my_app_name.meteor.com
```
Now LightSteelBlue will be running at that site url.

Please refer to the [Installation and Deployment](https://github.com/textbookmania/LightSteelBlue/wiki/Installation-and-Deployment) section for more information.

##Seeds
Seeds initialize the database collections.  

####Textbooks
There are 20 ICS textbooks currently available in the seeds.  

##Features  
####CAS Authentication  
This allows a secure experience for students. It is linked to their University of Hawaii accounts, and requires administrators to add them. This also allows for students to keep profiles to store their offers.  

####Students
Students will be able to reach out and find other students using this website. This section allows others to see what offers are available from other students. It also allows users to find others by their user IDs. 
Going to the Students section will show a list of student profiles. The user can either search through the list or use the find search bar to bring up a profile. Clicking on one of the students leads to his/her profile page. The profile page lists the students buy offers, sell offers, and messages. The messages are notifications for any offers that have been accepted. If this is the user's profile, then he/she will also be able to the edit his/her information. This information includes the first name, last name, and a profile image. There is also an option to show his/email on their profile for others to see. 

####Textbooks  
The textbooks can be accessed from the navigation bar. It will take users to the textbook list page shown below:  
![textbooklist](https://github.com/textbookmania/LightSteelBlue/blob/master/doc/lightsteelblue-textbooklist.PNG)  

This page displays the basic information for the textbooks. It is a list of the textbook image, title, author, and isbns. Clicking on the image of the textbook will reveal a pop-out box for the image of the textbook. This lets users see the book image at full screen. Clicking on the information area will lead users to more information about the textbook. This information not includes the edition and publisher of the textbook. The page also shows a list of all the buy offers and sell offers available for the book. Administrators will also be able to delete or edit the textbook from this page. 

####Offers  
Offers will bring up a page for both buy offers and sell offers. These are within a tabbed table.

Below shows the Buy Offers list:  
![buyofferlist](https://github.com/textbookmania/LightSteelBlue/blob/master/doc/lightsteelblue-buyofferlist.PNG)  


Below shows the Sell Offers list:  
![sellofferlist](https://github.com/textbookmania/LightSteelBlue/blob/master/doc/lightsteelblue-sellofferlist.PNG)  

Selecting the tab to list all the buy offers will show all the buy offers currently available, while the tab with sell offers will show all the sell offers available. From this page, users can also choose the buttons add buy or add sell to create buy or sell offers. These links will bring users to a form where he/she can fill out the information of the book. The information required is the book title, the offer, and the condition. Once submitted, the user should see his/her offer on the table.  

####Matching  
Matching allows Sell and Buy Offers to be matched by best-fit. It will also show all the available matches for a specific book. On this page, users will see a list of buy offers and sell offers. The offers are relative to counter-offers created for the current user. In the list of buy offers, the user will see all offers that match his/her current sell offers. In the list of sell offers, the user will see all offers that match his/her current buy offers.