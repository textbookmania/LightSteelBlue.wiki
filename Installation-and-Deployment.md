##Installation  
Installation of LightBlueSteel simply requires downloading the file. The source can be downloaded from [here](https://github.com/textbookmania/LightSteelBlue).  

####Downloading from ZIP  
This is the simplest option, which comes with everything required to run the most updated version of LightSteelBlue.  
Simply select the download ZIP option from the Github repository. From here, the files will need to be extracted. Once extracted, LightSteelBlue can be run from the command-line.  

####Downloading with GIT
This is slightly more complicated, but it is great for developers.  
Create a fork of the repository. From here, LightSteelBlue can be run from the command-line.  

To create a fork or clone, the desktop GUI can be used.  
Otherwise, the command-line code is shown below:  
```
git clone https://github.com/textbookmania/LightSteelBlue/
```

More information about forking a repository can be found [here](https://help.github.com/articles/fork-a-repo/).  
 
##Local Deployment  
Local Deployment is great for debugging or development. Local deployment lets the website update on the fly (as you save your code), and this means you can immediately see any changes you made.  

To run your website locally, navigate to the project folder. Then enter the app directory.  
In the app directory, run this command:
```
meteor --settings ../config/settings.development.json
```

##Global Deployment
Global Deployment should only be used when all bugs or features have been added. It is what you are going to show the world. Any changes that need to be made will require redeploying the website.  

To run you website for the world, navigate to the project folder. Then enter the app directory.  
In the app directory, run this command (replace my_app_name with an appropriate title):  
```
meteor deploy my_app_name.meteor.com
```