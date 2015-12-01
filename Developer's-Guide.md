##Getting Started
###Applications
LightSteelBlue has Information and Computer Science textbooks for the University of Hawaii seeded. However, this can easily be adapted for other media. Developers can either add to LightSteelBlue or apply for another project.  

###Source Code
The most important part for the developer is to obtain the most recent version of LightSteelBlue. This can be found [here](https://github.com/textbookmania/LightSteelBlue/). Developers should fork from this repository.  

To fork LightSteelBlue use:  
```
git clone https://github.com/textbookmania/LightSteelBlue/
```

###Debugging Locally  
Once the repository has been forked, a developer can immediately check how the website responds. A developer should run LightSteelBlue locally. This will allow on-the-fly changes.  

To run LightSteelBlue locally use:  
```
meteor --settings ../config/settings.development.json
```

Please refer to the [Installation and Deployment](https://github.com/textbookmania/LightSteelBlue/wiki/Installation-and-Deployment) section for more information.

###Meteor
LightSteelBlue utilizes the [meteor-example-uh-cas template](http://ics-software-engineering.github.io/meteor-example-uh-cas/). Therefore developers must familiarize themselves with [Meteor](https://www.meteor.com/). Developers may want to go through the [tutorial](https://www.meteor.com/tutorials/blaze/creating-an-app) before attempting to change LightSteelBlue. Also a basic working knowledge of HTML, CSS, and JavaScript is required.  

##Collections  
Meteor uses collections for storing persistent data. LightSteelBlue creates collections for Textbooks, Buy Offers, Sell Offers, and Users. Each has a defined Schema with properties and methods.  
Collections can be found in "LightSteelBlue/app/lib/collections".  

###Textbooks  
Textbooks contain:
Properties:  
* class  
  The ICS class the book is used for.
* title
* author
* isbn10
* isbn13
* edition
* publisher
* coverimage
Methods:
* addTextbook
* editTextbook

###Buy Offers

###Sell Offers

###Users

###Developer Additions


##Seeds
###Textbooks
###Features
##CAS Authentication
##Textbooks
##Buy Offers
##Sell Offers
##Matching