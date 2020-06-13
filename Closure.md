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

## Sources:
[MDN on Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)                        
[Fun Fun Function on Closures](https://www.youtube.com/watch?v=CQqwU2Ixu-U)        