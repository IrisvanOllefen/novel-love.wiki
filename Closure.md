# Closure

## Together with Hoisting
Closures work together with hoisting. This means that a function can remember the outside context that has been declared before the function is run. You can see JavaScript functions as not just functions, but also as closures.
Closures basically have access to older functions. This means, that when you have a function in another function, those inner functions can get access to those outer functions. 

### Basically
It becomes a little more clear in the following example code:
``` javascript
// Global Scope
var person1 = "person1"

function func1() {
  // local scope
  var person2 = "person2"
  
    function func2() {
    // local scope
    var person3 = "person3"
    
     function func3() {
     // local scope
     var person4 = "person4"
    
     console.log(person1)
    }
  }
}
```

### In My Own Code

Because I use a lot of event listeners, there is always another function inside my 'bigger' function.
**An example:**
``` javascript
document.querySelectorAll("form").forEach(function (element) {
  element.addEventListener("submit", function (event) {
    // adding submit event and function
    changed = false; // if the form is submitted, the value of changed turns back in to false
    console.log(event);
  });
});
```
As you can see above, I first have the line that tells the script that for each `"form"` element, the function with the parameter `element` should get used. And inside that function is an event listener, which has another function that tells it what to happen once, in this case, `"submit"` happens.           

This happens multiple times in my code.

## Sources:
Fun Fun Function. (2015, August 3). Closures - Part 5 of Functional Programming in JavaScript [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=CQqwU2Ixu-U