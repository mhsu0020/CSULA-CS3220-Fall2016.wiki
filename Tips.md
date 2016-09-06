## GitHub Classroom

* **The console says "Already up-to-date" when I try to commit**

 Make sure to add the files and commit your changes at your root folder (cd to your project top folder)

* **The page published on GitHub Pages doesn't show my changes**

 Make sure your local changes are both committed and pushed to remote. 


## Front-end Dev (HTML/CSS/JavaScript)


### Debugging Your Code

* **Use Chrome DevTools**
[https://developers.google.com/web/tools/chrome-devtools/?hl=en](https://developers.google.com/web/tools/chrome-devtools/?hl=en)

 Open with  Ctrl+Shift+I (Windows) or Cmd+Opt+I (Mac)

 The console tab allows you to view printouts (use console.log("my message") just like you used System.out.println() ), and the sources tab allows you view and edit HTML/CSS.

* **Using console.log()**

 Sanity check for debugging JavaScript code. Many times new JavaScript developers get confused on code execution order,   putting a console.log("message"); helps clarify that. You can also log objects/functions directly to see what's inside. For example,  

         var myObject = {name: "mike"};
         console.log(myObject);
         var myFunction = function(message){
             alert("my message is: "+message);
         }
         console.log(myFunction);

### Common Issues
* **My image/CSS/JavaScript file is not loading**

 For images, double check and make sure the directoy path/file names are spelled correctly with the correct case.

 For CSS and JavaScript files, check the same thing. Do some simple style rules/console.log() to see if the file is loaded then start from there. Open the developer console and look for any errors under the "console" tab.

* **My webpage is blank and not showing anything**

 Could be an issue with typos in your HTML document or JavaScript errors. Open the developer console and look for errors. Right-click on the page, click "inspect element", and check for HTML errors



