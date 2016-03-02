## Welcome to the AndroidDBvieweR wiki!  
  
Simply, AndroidDBvieweR is a desktop application which helps users to view the sqlite database of an android app. When it's come to viewing the sqlite database of an android app, there are so many applications out there to accomplish that task. But unlike most of those applications, there are two main key features in **AndroidDBvieweR**, which makes your life is lot easier.  
  
* **"ROOT" NOT NEEDED** - ROOTED android device allows users to view the database of any app installed in that device. Unfortunately, android is not allowing this option for UNROOTED devices. This is the very reason why the AndroidDBvieweR is developed in the first place. AndroidDBvieweR addresses only the apps which are configured for AndroidDBvieweR to be detected. Means, AndroidDBvieweR will not access the databases of certain apps, like downloaded and installed from [PlayStore](https://play.google.com/store), unless it is an app includes the configurations for AndroidDBvieweR.  

* **NO NEED TO IMPORT DATABASE FILE** - After configuring a sqlite database for an android app (Using `SQLiteOpenHelper`) and when that database is being first accessed, app creates a file and saves the database content in it. Most of android database viewing applications asks user to import this file to the application in order to view the database. So, changes being made to the database will save in the file that being imported and user will have to replace the app's database file from that imported file. AndroidDBvieweR has solved this problem so that changes made by the user are directly applying to the app's database.

AndroidDBvieweR can create, update, drop and view database tables. Also, can execute custom queries and re-use them from the history. Can run in all major platforms like **Windows**, **Ubuntu** and **Mac**. 
  
### Mechanism  
  
AndroidDBvieweR connects with an app(configured) via socket connection. Android debugger bridge (adb) has used to establish the socket connection between the AndroidDBvieweR and android app. Once a socket connection is established, AndroidDBvieweR and android app communicates with each other continuously through background processes.  
  
### Third party libraries  
  
* [Wagu](https://github.com/thedathoudarya/WAGU-data-in-table-view) - Used to arrange result-data in tabular format
* [org.json](http://mvnrepository.com/artifact/org.json/json/20140107) - Used to communicate between AndroidDBvieweR and android app, in JSON format
* [JTattoo](http://www.jtattoo.net/) - Used to set aluminium look and feel for the AndroidDBvieweR  
