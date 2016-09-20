# Back End Development Tips

## Compilation Problems

### JSTL tag compilation error in JSP

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/jstlerror.png]]

Make sure the jstl jar is to the lib folder under the tomcat directory, and make sure it is the tomcat you added to eclipse.

### Servlets don't compile

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/servletcompileerror.png]]

Make sure tomcat is added under right click on project -> properties -> targeted runtimes and it is selected

## CS3 Errors

###  Unsupported major.minor version 52.0

[[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/blob/gh-pages/images/jvmerror.png]]

Make sure API compliance for the project is set to 1.7, as mentioned in the dev environment setup