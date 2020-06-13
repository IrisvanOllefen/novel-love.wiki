# Context

## Difference between Scope and Context

There is a difference between scope and context, they are definitely not the same. Every function has a scope and a context that are associated with it. Scope is function-based and context is object-based. This means that scope can access a function when it is invoked and context is always the same value of the `this` keyword.

## The `this` keyword

How a function is invoked is usually how context is determined. A function can be called as a method of an object. The `this` keyword is then set to the object on which the method is called.

``` javascript
var thing = {
  abc: function() {
    return this;
  }
};

thing.abc() === abc; // true
```

If it is called as an unbound function, the `this` will become the global context or the window object in the browser by default.

## The Call Stack

A call stack is the place where the computer stores its context. Every time a function is called, the current context is stored on top of this stack. When a function returns, it removes the top context from the stack and uses that context to continue execution.

## Sources:

Haverbeke, M. (2018a). Eloquent JavaScript, 3rd Edition (Third Edition, Vol. 2018). Amsterdam, Netherlands: Amsterdam University Press.
Morr, R. (2013, August 16). Understanding Scope and Context in JavaScript | Ryan Morr. Retrieved June 13, 2020, from http://ryanmorr.com/understanding-scope-and-context-in-javascript/