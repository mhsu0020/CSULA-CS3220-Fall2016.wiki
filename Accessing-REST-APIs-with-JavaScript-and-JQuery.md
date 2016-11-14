For lab 6, you will need to access public REST APIs using JavaScript. Make sure to try out the requests with Postman before writing code to parse the response.

## Tutorials (Read First)
* Mozilla AJAX tutorial with Plain JavaScript: [https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started](https://developer.mozilla.org/en-US/docs/AJAX/Getting_Started)

AJAX stands for Asynchronous JavaScript and XML (although we will be mostly using JSON as data transfer representation). When you make an AJAX request with JavaScript, the code/page is not paused or reloaded (not synchronous). Once the response is recieved, a callback function gets triggered, and you can use the data there. This is very similar to how we did event handling in lab 2, where we have event handler callback functions for each UI event.

## Plain/Vanilla JavaScript Example

Here is the example we did in class using just plain JavaScript(no external libraries): 