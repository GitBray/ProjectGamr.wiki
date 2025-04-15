
How to connect Frontend and Backend (assumes already downloaded the software)
MySQL ← XAMPP → Android Studio 
On MySQL:
Make the database you plan on using for the project

On XAMPP
When downloading use default settings
 After downloading, open the app, (XAMPP Control Panel)
Upon opening the software, click ‘Start’ on the rows Apache and MySQL
If MySQL doesn’t work, it is most likely a port error, change the port to 3307 by clicking the ‘Config’ button, there are two instances where you need to change the port.
On the files downloaded with the software, find the files and scroll down to the file named, “htdocs”, in the file, make a new file and insert the php files needed inside that file. (IMPORTANT) Make sure in the php files, the same password you use for your MySQL is in it when you use “new mysqil” or it won’t have access to the database.
“new mysqil” is a call for a new sqli and the contents inside is the call to a MySQL database
Then go back to main files then click on apache, then conf, then extra where you scroll down to the file httpd-vhosts.conf, edit the file by adding this code below:
<VirtualHost *:80>
    DocumentRoot "C:/xampp/htdocs"
    ServerName localhost

    <Directory "C:/xampp/htdocs">
        Options Indexes FollowSymLinks Includes ExecCGI
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
(code provided from ChatGPT)
which will know how to handle requests to localhost, serves the php files from the correct folder, and gives the app access to the backend

On Android Studio
Open AndroidManifest.xml and add the code:
<uses-permission android:name=”android.permission.INTERNET” /> which gives the app access to the internet. 

Open build.gradle.kts (:app) and add implementation inside the “dependencies” section for retrofit2 for access of which ip address you are using.
Add kt files for users: which gives the layout for the data class User, for your Api services, or your php files, one that uses retrofit: on this one, you will need to have a constant for the ip address you are using which would be your machine’s ip address, then it creates 1 shared Retrofit instance where gives you access with the php files. 
(Code for the last two steps were made by ChatGPT)
