## Compilation Problems

### JSTL tag compilation error in JSP

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/jstlerror.png]]

Make sure the jstl jar is to the lib folder under the tomcat directory, and make sure it is the tomcat you added to eclipse.

### Servlets don't compile

[[https://githeub.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/servletcompileerror.png]]

Make sure tomcat is added under right click on project -> properties -> targeted runtimes and it is selected

## Tomcat Errors

Always read the error message carefully.

###Port already in use

Error that looks like the following:

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/portalreadyinuse.png]]

This means you have a Tomcat server already running locally. Under the Servers tab in the same window as the console tab, click on the existing running servers and stop it.

If eclipse crashed on you before, you restarted eclipse, and you are seeing the message, most likely eclipse failed to kill the tomcat process on your machine. Open task manager on your computer, find any eclipse/Java processes running (the Java process is mostly likely tomcat), and kill them.

## CS3 Errors

###  Unsupported major.minor version 52.0

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/jvmerror.png]]

Make sure API compliance for the project is set to 1.7, as mentioned in the dev environment setup