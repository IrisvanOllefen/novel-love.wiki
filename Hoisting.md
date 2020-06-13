# Hoisting

## What is it?

Hoisting is all about execution contexts in JavaScript. MDN tells us the strict definition of hoisting: "The variable and function declarations are physically moved to the top of your code, but this is not in fact what happens. Instead, the variable and function declarations are put into memory during the compile phase, but stay exactly where you typed them in your code". This basically means the following: before a browser executes the JavaScript in your browser, it first has to compile it in to its memory. It does this in multiple stages and this makes hoisting possible. It first remembers all the variables and functions available, and then goes over the code a second time, reading the rest. This makes no physical changes in your code, but does make it easier for a browser to execute your code. The only thing that gets hoisted is the declarations, so not the initializations.

## Sources:
MDN. (2020b, March 27). Hoisting. Retrieved June 13, 2020, from https://developer.mozilla.org/en-US/docs/Glossary/Hoisting