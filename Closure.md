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

I did not really deal with a lot of closure in my code. I don't think that is a bad thing. I think the example above makes it quite clear, I understand how it works, but I just did not really have to use it in my own code.


## Sources:
Fun Fun Function. (2015, August 3). Closures - Part 5 of Functional Programming in JavaScript [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=CQqwU2Ixu-U