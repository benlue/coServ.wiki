Assuming you've read previous articles in the coServ wiki, the following concepts should be no strangers to you:

* A web page is a composition of regions and blocks.
* A block is a MVC entity by itself, and a block can be reused in various pages.
* Blocks can by dynamically embedded or reloaded into a page.

As you getting familiar with coServ, you'll notice the concept of "blocks" is really the corner stone of the coServ architecture. In this article, we'll explore the magics of blocks.

## The MVC Pattern
You can use up to six files to define a block: a node.js module to define its model, three other files (HTML, CSS and language resource bundle) to define its view, a js file to shape up its controller, and an auxiliary file for both the view and the controller.

The HTML file is actually a HTML template, and so is the CSS file. Using templates make web design more powerful, but the real magic comes from how coServ handles models and controllers.

### The Block Controller
Each block is assigned a controller implemented in Javascript running on browsers. The controller is wrapped up as an object so you don't have to worry about naming collisions (that is function and variable names are scoped within the controller and you don't have to worry about using the same name in different controllers). coServ automatically wraps up block controllers just like node.js does for modules.

There are no required methods (functions) for a block controller. However, if you want to initialize your block, you can implement the startup() method.

    ctrl.startup = function()  {
      // initialize your block here
    };

ctrl.startup() will be invoked when a block is fully loaded and rendered on the browser.

Functions defined as ctrl.xxxx will be exposed to the outside world. In other words, such functions can be accessed from HTML. The sample code below shows just that:

    ctrl.extFunction = function()  {
      // this function is visible outside of the controller
    };

    function  intFunction()  {
      // this function is only visible to the controller.
    };

A block controller will not be very useful if it cannot be accessed from HTML. However, there are two issues make it not as simple as it seems to be. First, the same block can be instantiated multiple times in the same page so block controllers cannot be assigned with static names. Secondly, blocks can be dynamically embedded or reloaded into a page so their controllers will be dynamically loaded and assigned names as well. Due to the above reasons, it's just not possible to know the variable name of a block controller at the time when we're coding HTML. To solve the problem, coServ uses a 'ctrl' variable to point to the controller. The following code snippet shows that:

    <a href="..." onclick="<%=ctrl%>.doClick();">this is a link</a>

