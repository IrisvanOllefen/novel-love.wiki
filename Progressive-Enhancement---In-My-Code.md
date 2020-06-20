# How did I use PE in my own code?

Here I will explain what I did exactly and how it works. I added two progressively enhanced features to make the usage of my dating-app feature more enjoyable and reliable.

## One: Unsaved Changes Pop-Up

If a user decides to edit their profile, it's a good idea to save the changes made before returning to the home page. But, sometimes people forget to click on the save button. So, I added some JavaScript code that will show a pop-up if there are unsaved changes and asks if you really want to leave the page.

**Here is the code:**
``` javascript 
let changed = false;

window.addEventListener("beforeunload", function (e) {
  if (changed) {
    e.preventDefault(); 
    e.returnValue = "";
  }
});

document.querySelectorAll("input").forEach(function (element) {
  element.addEventListener("keyup", function (event) {
    changed = true;
    console.log(event);
  });
});

document.querySelectorAll("form").forEach(function (element) {
  element.addEventListener("submit", function (event) {
    changed = false;
    console.log(event);
  });
});
```

**I'll explain it in several parts:**

- I first had to declare the variable named `changed` since I had to use it in multiple function scopes so I could not define it in one of the functions. And since we do not want to have the pop up appear always, the first value is false.
``` javascript
let changed = false;
```

- Then, I used the event called `"beforeunload"` which I learned about thanks to MDN. I made a function with a parameter called `e`. I used an if statement that checked to see if changed is false (we declared that earlier), the default should be prevented. This means that the pop up does not show up every time. The returnValue is a thing that Chrome requires to be set.
``` javascript
window.addEventListener("beforeunload", function (event) {
  if (changed) {
    event.preventDefault(); 
    event.returnValue = "";
  }
});
```

- Next, I had to select all the inputs. And then, using `.forEach` I created a function. This function uses the `"keyup", event listener and adds another function which changes the variable changed into true. I then logged this to my console to make it easier during development.

```javascript
document.querySelectorAll("input").forEach(function (element) {
  element.addEventListener("keyup", function (event) {
    changed = true;
    console.log(event);
  });
});
```

- There was just a tiny bug that was created thanks to the previous code. Since my submit/save button was also an input, the pop up would still show, even if I pressed the save button, that meant I needed a bit more code to stop that from happening. It looked quite a bit like the code above. It selects the `"form"` element instead of all the `"input"` elements. Then, adding the event listener `"submit"` and calling the function that changes the value of changed to false, solved this last issue.

``` javascript
document.querySelectorAll("form").forEach(function (element) {
  element.addEventListener("submit", function (event) {
    changed = false;
    console.log(event);
  });
});
```

## Two: Immediately Show Uploaded Picture

When a user has a profile picture already on their profile, you can see it on the edit profile page. But, if the user decides to change that picture, it only changes after a re-fresh of the page. This is not very convenient, lacks feedback and can make the overall experience a little less good. That's why I wanted to use progressive enhancement to make it possible to immediately show the changed picture.

**Here is the code:**

``` javascript
document.querySelectorAll("input[type=file]").forEach(function (element) {
  element.addEventListener("change", function (event) {
    const reader = new FileReader(); // FileReader is eigenlijk een API van de browser waarmee je kan zeggen "Hey ik wil dit bestand uitlezen"
    reader.readAsDataURL(event.target.files[0]);
    reader.onload = function (e) {
      document.getElementById("uploadedimage").src = e.target.result;
    };
  });
});
```

**This is what I did:**
- I used `document.querySelectorAll` to select the only input that had a file type. This is basically the same as the CSS selectors (very convenient). 
- I then used `.forEach` again to call a function with the parameter `element`.
- Inside the function, I added an event listener called `"change"` and gave it another function with the parameter `event`.
- Inside that second function, I created the variable reader. I gave it the value `new FileReader()` which is basically an API from the browser itself with which you can say "Hey I want to read this file.".
- Afterwards, I used this line:
``` javascript
reader.readAsDataURL(event.target.files[0])
```
- The `event.target.files[0]` is used because it then sees the files as an array. And since we want the first item, you say `[0]`.
- The read.readAsDataURL makes it clear that you want to receive it as a URL, which makes it easier to use it in code.
- And last, the `reader.onload` gives another function with the parameter `e`, which gets the source from the uploaded image by it's ID and calls it `e.target.result`.

## To Conclude

This is how I added progressive enhancement to my feature. I found it very interesting, and liked discovering more and more things to add to my code and ways to do so.

### I used the following sources for my code:
MDN. (2019a, March 23). WindowEventHandlers.onbeforeunload. Retrieved June 20, 2020, from https://developer.mozilla.org/nl/docs/Web/API/WindowEventHandlers/onbeforeunload                                  
Nega developer. (2015, May 24). Get blob image from file input using jQuery [Forumpost]. Retrieved from https://stackoverflow.com/questions/30424121/get-blob-image-from-file-input-using-jquery
