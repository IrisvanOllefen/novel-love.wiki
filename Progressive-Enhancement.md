# Progressive Enhancement

## Desk Research about Progressive Enhancement

I did desk research to get more familiar with the concept of Desk Research. It was quite interesting. Let me show you what I found.

### Fronteers - Developing with Progressive Enhancement

The term progressive enhancement was first used in 2003 by Steven Champeon and Nick Finck.

In the past years, a lot of new devices have gotten on the market, and this means that users will visit websites on other things than just their laptop, iPad or mobile phone. This is why we are getting involved in lots of different opportunities in the browser.

When you are a developer, you obviously want to deliver a rich and interactive experience to your user or visitor. And this is well possible on the newer laptops and cellphones. But, on the older browsers and less new cellphones, these things might not be as good of a possibility.

This is why __Progressive Enhancement__ is important. You begin with the basic user experience, and then evolve it step by step when you are sure that a certain browser supports it.

#### In Practice

There are two ways to do this, according to Fronteers.

##### Number One: On browser level

On the browser level, you can use a technique called 'cutting the mustard'. This basically means that a basic experience is created with HTML, very simple CSS and no JavaScript. Then, thanks to feature detection, you can divide the older from the newer browsers. You can do this with the following piece of code.
``` javascript
if ('querySelector' in document) {
    // enhance the application
}
```
So, this means that when the browser passes the 'cut the mustard' test, it gets a classname called enhanced added to the HTML tag. Then, in that class there is enhanced CSS added. JavaScript can get scoped inside that class as well.

##### Number Two: On component Level

Once you've figured it out on browser level, you can create a system with components instead of using complete webpages.

#### To Summarize

* Progressive enhancement offers methods like feature detection that we can use and offer to modern browsers, whilst the basic user experience stays the same for less capable browsers.
* Progressive enhancement also makes it possible for browsers to still be usable, even when there are unstable internet connections.

### Chris Heilmann - Stumbling on the escalator

Chris started the blog post with a story about how he and Aaron Gustagson used a quote from the American Stand-up comedian named Mitch Hedberg about his insight about escalators.

> "An escalator can never break -it vcan only become stairs. You would never see an "Escalator Temporarily Out of Order" sign, just "Escalator Temporarily Stairs. Sorry for the convenience. We apologize for the fact that you can still get up there."

This is what our technical solutions should be like, like escalators. The interesting this is that they still work when technology fails them. 

People are very used to escalators working, that when they step on to them and they don't work, people are confused for a second. This is the same on the web, because people that always have strong connection or the newest phone are always used to the escalator working. But, that doesn't mean that if some day, the connection is less powerful, it can't be used anymore.

The job of people who work in tech is to make sure that people can find what they went online for. It has to be convenient and fast, and can require a bit of work.

### Smashing Magazine - Progressive Enhancement: What it is, how to use it

Progressive Enhancement is a methodology that allows web developers to concentrate on building the best possible websites, keeping the issues and possibilities in mind. 

You basically start off with a 'rock-solid' foundation and then start adding enhancements to it once you know that a user-agent can handle an improved experience. 

There is a difference between Graceful Degradation and Progressive Enhancement. When you use Graceful Degradation, you go from complexity to simplicity. When using progressive enhancement, you are actually doing the opposite. This is what makes end results strong. Progressive Enhancement basically forces you to make a plan for your project, and make sure it is a functional system that also works in the easiest web technologies. Once you have this, you have a strong foundation to fall back on.

Projects that use Progressive Enhancement can be easier to maintain. If the focus is on "first principles", developers can concentrate on more complex sections of system interaction, without having to worry about the foundation. It can also be helpful for your users, because it gives them security to know that they can still visit your website, even when there are less convenient internet connections.

#### How to Use it
* Layer one consists of clean and semantic HTML. This makes it easy for robotic user-agents to navigate through the content of your website, because everything is text-based and speech-based.
* Than, layer two is CSS. This gives user-agents who are visual based the opportunity to see, display or alter the visual representation of the content on your website.
* The last layer is JavaScript. The user-agents that are actually capable of using it can then provide users the enhanced usability.

### freeCodeCamp - What is Progressive Enhancement and Why It Matters
Progressive Enhancement is a way to give users a basic user experience and cross compability across browsers to ensure stability.

These are the core principles of the Progressive Enhancement strategy:
* Basic content should be accessible to all web browsers.
* Basic functionality should be accessible to all web browsers.
* Enhanced layout is provided by externally linked CSS.
* Enhanced behavior is provided by externally linked JavaScript.

### Sources:
Veroude, S. (2015, May 18). Ontwikkelen met progressive enhancement · Fronteers. Retrieved May 11, 2020, from [https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement](https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement)
Heilmann, C. (2012, February 16). Stumbling on the escalator | Christian Heilmann. Retrieved May 11, 2020, from [https://christianheilmann.com/2012/02/16/stumbling-on-the-escalator/](https://christianheilmann.com/2012/02/16/stumbling-on-the-escalator/)
Dwyer, S. (2009, April 22). Progressive Enhancement: What It Is, And How To Use It? Retrieved May 11, 2020, from [https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
Dubey, P. (2018, November 7). What is Progressive Enhancement, and why it matters. Retrieved May 11, 2020, from [https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/](https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/)

