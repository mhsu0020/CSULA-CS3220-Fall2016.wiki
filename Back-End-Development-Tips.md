## Common FAQ

* What do you mean by "don't hardcode the data" for Lab 3 Part 1?

Since we are using Java Servlets and JSPs to implement the MVC pattern, all model data (Events, Users, EventOrgs) should be retrieved in the Servlet controller, then pass on to the JSP view via request.setAttribute. Do not manually create the event names/orgs data in the JSP/HTML.

Please see the [QuizMVC Example](https://github.com/mhsu0020/CSULA-CS3220-Fall2016/tree/master/lecture4-backend-j2ee-intro/code/QuizMVC), specifically [Quizzes.java](https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/master/lecture4-backend-j2ee-intro/code/QuizMVC/src/Quizzes.java#L61) and [Quizzes.jsp](https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/master/lecture4-backend-j2ee-intro/code/QuizMVC/WebContent/WEB-INF/Quizzes.jsp)

## Compilation Problems

### JSTL tag compilation error in JSP

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/jstlerror.png]]

Make sure the jstl jar is to the lib folder under the tomcat directory, and make sure it is the tomcat you added to eclipse.

### Servlets don't compile

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/servletcompileerror.png]]

Make sure tomcat is added under right click on project -> properties -> targeted runtimes and it is selected

## "My project doesn't work" errors

First, identify the type of error. Does the project compile? Check the Servlets and the JSPs.

Is it returning a error code?

* If it's 404 not found, it means that the resource path is incorrect. Check your Servlet mapping and the "Context Root" under "Web Project Settings" in the project properties to see where to navigate to.

* If it's 500, it is a server side error. Something in your Servlet or JSP is causing issues. Read the error message carefully to identify the culprit

### The "reset everything and see if it works" method

If all fails, perform the follwing steps:

* Stop the tomcat server by pressing the red square
* Right click on the server under the "Servers" tab, then click on "Clean". This will clear the deployed files in the Tomcat instance

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/cleantomcat.png]]

* Restart Eclipse

If you can't find the window with these tabs, you probably accidentally closed it. Go to Window -> Perspective -> Reset Persepctive, then reset it to Java EE defaults.

## Tomcat Errors

Always read the error message carefully.

###Port already in use

Error that looks like the following:

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/portalreadyinuse.png]]

This means you have a Tomcat server already running locally. Under the Servers tab in the same window as the console tab, click on the existing running servers and stop it.

If eclipse crashed on you before, you restarted eclipse, and you are seeing the message, most likely eclipse failed to kill the tomcat process on your machine. Open task manager on your computer, find any eclipse/Java processes running (the Java process is mostly likely tomcat), and kill them.

###Generic Tomcat error with no error message

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/tomcatgeneric.png]]

Something is causing Tomcat to not start up. Look at the console tab and see the specific error. Most likely it has to do with two servlets having the same url mapping (leftover from copy-pasting classes). If you can't find the console tab, click on "Window" on the top, then persepctive, then reset perspective.

## CS3 Errors

### Cannot Connect to CS3 Server via Putty/WinSCP/Filezilla

* Make sure you are using the correct username and password
* Make sure you are using SFTP to transfer files, instead of FTP. Google to see how to use SFTP for your client.
* Make sure the port number is left as the default setting, which is 22

### The "I'm confused where to put my files" Problem

Read the CS3 deployment guide carefully:

* All the files and subfolders under the project build/classes folder should be transferred to the www/WEB-INF/classes folder under your CS3 account. If your classes are in packages, they should be in their respective package directories.
* All the files and subfolders under the project WebContent folder, including the images/css/js folders and excluding the META-INF subfolder, should be transfered to the www folder under your CS3 account.

Here is what it might looklike. The filenames of course can be different since you might have different Servlets/Java classes/JSP file names:

Under the www folder:

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/cs31.png]]

Under the www/WEB-INF folder:

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/cs32.png]]

Under the www/WEB-INF/classes folder:

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/cs33.png]]

###  Unsupported major.minor version 52.0

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/jvmerror.png]]

Make sure API compliance for the project is set to 1.7, as mentioned in the dev environment setup