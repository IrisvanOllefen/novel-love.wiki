# Scope

## Global Scope

### What is the Global Scope?
A global scope means the entire program. So, when making a variable that is not in a specific function or something else, it will be in the global scope. Things inside of a global scope can be called anywhere in the program and work.

### How do we use them?
There are multiple reasons why it is a good idea to use a global scope instead of a local scope. The writer of the book You Don't Know JavaScript, who goes by the name of Getify explains three main ways to use global scope:

- Some developers like to use ES modules directly instead of transpiling them in to other module-bundle formats. These files get loaded by the JS environment as individual bundles. Next, each module imports references to any other module it needs access to. This can only be done when using a global scope.
- The second way is when you use a bundler in the building process. Getify explains that these files usually get concatenated together before they actually go to a browser or any other JS engine. As you can imagine, these only process the bigger files, and don't pay attention to any local scopes. That means you need to use global scopes for things to be noticed.
- The third reason to use global scope has to do with all bundler tools, files, etc. If you have no surrounding scope that keeps all these loose pieces together, the global scope is the only one that will make them work together.

## Block Scope and Function Scope

There is also a difference between local scopes. These two are called the block scope and the function scope.

### Block Scope

The block scope works with the keywords `let` and `const`. When you declare variables using this keyword, they will be put in the block statement. MDN mentions that a block statement allows multiple statements, even if JavaScript only expects one statement. This combining of statements in to blocks is seen as a common practice in JavaScript. Blocks are used a lot in association with `if...else` and for statements. The most important thing to remember is that a block scope exists within curly brackets.

### Function Scope

The function scope is the opposite of a block scope and works with the `var` keyword. A function scope exists within a function. I think the difference between these two scopes will become more clear in the code example below.

``` javascript
// global scope

function greetings() {
  // function scope / local scope
  var person1 = "person1" // function scope / local scope

if(true) { // block scope, the same local scope
  let person2 = "person2" // block scope
}

console.log(person1); // returns person1
console.log(person2); // returns ERROR, person2 is not defined
}
```

### How did I incorporate this?

I have mainly used function/local scopes in my code, and sometimes this also incorporates a block scope. I did this to contain a good overview of my code. There were also sometimes things that I had to call outside of a function, those were obviously placed in the global scope.

An example of this from my own code:
``` javascript
app.get("/edit-profile", async (req, res) => { // local scope
  if (!req.user) { // block scope inside local scope
    res.redirect("/"); // block scope 
    return;
  }
  res.render("edit-profile", { // local scope inside local scope 
    title: "Edit Profile Page", 
    user: req.user, 
  });
});
```

### Sources

Haverbeke, M. (2018c). Eloquent JavaScript, 3rd Edition (Third Edition). Amsterdam, Netherlands: Amsterdam University Press      
G. (2020, March 5). getify/You-Dont-Know-JS. Retrieved June 13, 2020, from https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/scope-closures/ch4.md    
MDN. (2020d, May 26). Block Scopes. Retrieved June 13, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/statements/block       
MDN. (2020e, May 27). Function Scopes. Retrieved June 13, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/function