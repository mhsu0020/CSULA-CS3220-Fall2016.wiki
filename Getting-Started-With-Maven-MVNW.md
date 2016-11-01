# Linux/OSX Permission Errors

Go one-level up from the project folder:
```
cd ../
```

Then change permissions of the entire folder:
```
chmod -R 777 YOUR_PROJECT_FOLDER_NAME
```

remember to cd back in the project folder.

# OSX JAVA_HOME

For OSX, use the following command to locate where Java is installed: /usr/libexec/java_home -v 1.8

You can also directly export it as JAVA_HOME and it should work: export JAVA_HOME=`/usr/libexec/java_home`

To ensure that this command is run everytime when you create a terminal, you can add the export command to the ~/.bash_profile file under your user profile directory. 

See [http://stackoverflow.com/a/15826712](http://stackoverflow.com/a/15826712)

# Create New Vanilla Dynamic Web Projects Using the Provided Starter

* Clone the repository
* Update the group/artifact/versionId in pom.xml
* Add required dependencies
* Run ./mvnw eclipse:eclipse to generate eclipse project files, then using import existing project in eclipse 


# Converting Existing Eclipse Vanilla Dynamic Web Projects to Maven Projects

* Move the files under src to src/main/java
* Move the files under WebContent to src/main/webapp
* Delete the jar files in lib and use pom.xml for dependencies
* Update the group/artifact/versionId in pom.xml
* Re-import the project to eclipse by running ./mvnw eclipse:eclipse, then import existing project