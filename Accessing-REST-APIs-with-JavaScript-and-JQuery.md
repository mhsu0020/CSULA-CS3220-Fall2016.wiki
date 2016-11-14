For lab 6, you will need to access public REST APIs using JavaScript. Make sure to try out the requests with Postman before writing code to parse the response.

## Tutorials (Read First)
* Mozilla AJAX tutorial with Plain JavaScript: [https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started)

AJAX stands for Asynchronous JavaScript and XML (although we will be mostly using JSON as data transfer representation). When you make an AJAX request with JavaScript, the code/page is not paused or reloaded (not synchronous).

Once the response is recieved, a callback function gets triggered, and you can use the data there. This is very similar to how we did event handling in lab 2, where we have event handler callback functions for each UI event.

## Plain/Vanilla JavaScript Example

Here is the example we did in class using just plain JavaScript(no external libraries): 

[https://github.com/mhsu0020/CSULA-CS3220-Fall2016/tree/master/lecture9-rest/code/datagov-alt-fuel](https://github.com/mhsu0020/CSULA-CS3220-Fall2016/tree/master/lecture9-rest/code/datagov-alt-fuel)

## Using JQuery

As you can see from the above example, there is lots of extra code just for checking browser compatibility. To avoid writing browser checking code for AJAX requests, using JQuery AJAX libraries can simplify your code.
JQuery is a very popular JavaScript library that provides cross-browser AJAX functionalities and query selector APIs if the browser doesn't provide it.

### Adding JQuery to your front-end application

Add the CDN script tag to your HTML. You can also download the jQuery file and load it locally.

```
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
```

In the function expression, pass in the jQuery global object like so:
```
(function($) {

   ....

})(jQuery);
```

### Using JQuery to make requests and using parsed response

```
      //JQuery get JSON request. If you want to set headers, you must use the full ajax function via http://api.jquery.com/jquery.ajax/
      $.getJSON(url, function(data) {
        //JQuery parses the JSON string using JSON.parse for you. data is now a JavaScript fuel object        
        displayFuelHTML(data);
      });
```
There are lots of JQuery tutorials available online for further learning.
