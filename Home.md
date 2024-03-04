Welcome to the TwitchBot wiki!

# Documentations For Reference
1. Twitch Dev Documentation 
 [Twitch Dev](https://dev.twitch.tv/docs)
2. Twitch Tmi.js Documentation 
[tmi.js](https://tmijs.com/)

# Installation or Setup

### Setup Folder

   * Click on Code --> Download ZIP File --> Extracted the ZIP file.  
   * Or you can `git clone https://github.com/gbowne1/TwitchBot.git` enter this command to your local repo.
   
   * Change Directory `cd TwitchBot`.

### Configure .env file `TwitchBot\src\server\.env-example`

   * Set Port for 3000 or 8080 `PORT = 3000`
   * Set up MongoDb URI can be Atlas or Compass, here is sample youtube [MongoDB setup](https://www.youtube.com/watch?v=iA51dgWq4Ok) .
        * [MongoDb Creating Database Documentation](https://www.mongodb.com/docs/atlas/getting-started/)
       1. Sign Up if you don't have an account or Sign In already have an accound, sign up or sign in using github or google account.
       2. Signing Up new user it asks few questions, answer those like below mentioned image or answer them according your requirements.
          
![Screenshot (330)](https://github.com/loki4514/TwitchBot/assets/80893814/58dc4959-6845-469e-b929-fcef30a218bc)

       3. It takes to you Deploy your database page.
          Select free tier "M0 Free" tage.
          Cloud Provider can select any three or just leave it to default. 
          Select your nearest region.
          Give a name to cluster.

        4. Creating a Collection

           Under "Security" --> Quick Start. Enter your username and password, and then press "Create User". 
           Scroll Down to add IP Address, for time being add your current IP Address and click "Finish and Close" Button.
           Click on Connect --> "Compass"/"MongoDb for Vs code" --> Under "Copy the connection string, then open MongoDB Compass" this section you will find a Mongo Db cluster Address and paste it .env-example file. 


***

       
        1. Set up MongoDb for Compass
        Download MongoDB GUI from [Mongdb GUI](https://www.mongodb.com/try/download/compass) select type of a OS you have and then click on Download.
        Sample Video for Windows Os [Windows](https://youtu.be/OiMOQr457Qs?si=xpJ4U01ZZk1eOgLa).
        Sample Video for Mac OS [Mac](https://www.youtube.com/watch?v=8gUQL2zlpvI) . 
        Sample video for Ubuntu [Linux](https://www.youtube.com/watch?v=HSIh8UswVVY).
        Note : For windows have to set path for MongoDb GUI to run it from terminal/cmd, to verify has proper path enter `mongo --version` or `mongod --version` .
        After installation takes to 'New Connection' portal inside URI field as default uri is mentioned, can change or leave it to default --> Click Connect 
        Create New Database 'Database (+)' (to create new database) --> Mention DataBase name and collection name. 
        Copy the URI and paste it .env-example file to get URI it would look like this `mongodb://localhost:12345/Twitch`.



   * Enter your twitch username, password and channel name.


### Downloading Packages and Running Server
   * Install client packages `cd src/client` -> `npm install`
   * Install server packages `cd src/server` -> `npm install`





  



