Making a local copy of the database to test out allows for faster and easier changes to be done to the server for testing before implementing to the live server which is hosted on another network. This is mainly cloning a copy of the database to be able to be used locally for testing which could potentially cause the live server to stop working by accident.

## Before setting up local database server

Download and install [Visual Studio](https://visualstudio.microsoft.com/downloads/%20), make sure to also install Python development tools during this installation.  https://visualstudio.microsoft.com/downloads/  
Download and install MySQL Workbench 8.0

## Setting up local database server

With MySQL Workbench open, create a new connection as shown below and access it.

![](https://i.imgur.com/KyEtOqW.png)
 
Once connected, right click in the navigator on the left of the screen and select ‘create schema’ which will open a new tab, name the schema something recognisable for the project and apply. 

![](https://i.imgur.com/wloIMBO.png)
![](https://i.imgur.com/WmlBcuR.png)
   
After creating the schema, double click on the schema in the navigation tab to select it and then copy all of the text in the file TeachingDatabase/Database documents/SQL.txt into a query then run the query.

![](https://i.imgur.com/U4CZino.png)

Now, look for the folder TeachingDatabase/API/teachingDB_API located in the GitHub folder and copy it to elsewhere on your computer as a local clone of the database.

![](https://i.imgur.com/HIp93wY.png)

With the copied folder of ‘teachingDB_API’ in a new location on your PC, right click on the folder and select ‘Open with Visual Studio’

![](https://i.imgur.com/nKTHbCW.png)

Once Visual Studio opens, a list of the files inside teachingDB_API should show up, open up classDb.py and set the ‘user’ to match the username used for the MySQL connection and password to match the MySQL connection password like so.

![](https://i.imgur.com/Ez6Mrtg.png)
![](https://i.imgur.com/RVG3w8U.png)

Once this is done you just need to open up the teachingDbMain.py file in Visual Studio and begin debugging to start running the cloned local database server.

![](https://i.imgur.com/5qJgARE.png)

You can access this instance of the local database server by going opening the link http://localhost:8080/home which takes you to the home page of the local server

