Assuming you've read previous articles in the coServ wiki, the following concepts should be no strangers to you:

* A web page can be composed of regions and blocks.
* A block is a MVC entity by itself, and a block can be reused in various pages.
* Blocks can by dynamically embedded or reloaded into a page.

As you getting familiar with coServ, you'll notice the concept of "blocks" is really the corner stone of the coServ architecture. In this article, we'll explore the magic of blocks.

## The MVC Pattern
You can use up to six files to define a block: a node.js module to define its model, three other files (HTML, CSS and a language resource bundle) to define its view, a js file to shape up its controller, and an include file to import CSS/Javascript files required for that block.

The HTML file is actually a template, and so is the CSS file. Both HTML and CSS templates allow you to incorporate results from the data model. Using CSS templates is especially interesting. Since CSS is part of the view constitution, writing CSS without knowing what data model is could make CSS unnecessarily tedious and complicated. To explain that, let's assume you want to implement a weather app whose background image will reflect the weather condition. Without CSS templates supported in coServ, we'll have to specify several CSS rules for each weather condition (cloudy, rainy, windy, etc) and to pick up the proper CSS rule in the HTML template according to the weather condition. With CSS templates supported in coServ, implementing such a feature is much easier:

    <%
      function  bgImage(weather) {
        var imgFile;
        if (weather === ‘cloudy’)
            imgFile = ‘cloudy.png’;
        else  if (weather === ‘rainy’)
            imgFile = ‘rainy.png’;
        else
            imgFile = ‘clearSky.png’;
    
        return imgFile;
      };
    %>
    
    body { 
      background-image: <%= bgImage(value.weather); %>; 
    }

As shown in the above example, which background image to be used can be decided by a Javascript function, and then assigned to the body background.

Using templates make web design more powerful, but the real magic comes from how coServ handles models and controllers.

### The Block Controller
Each block is assigned a controller implemented in Javascript running on the client side (browsers). The controller is wrapped up as an object so you don't have to worry about naming collisions (function and variable names are scoped within the controller and you don't have to try to avoid using the same name in different controllers). coServ automatically wraps up block controllers just like node.js does for modules.

There are no required methods (functions) for a block controller. However, if you want to initialize your block, you can implement the startup() method.

    ctrl.startup = function()  {
      // initialize your block here
    };

ctrl.startup() will be invoked when a block is fully loaded and rendered on the browser.

Functions defined as ctrl.xxxx will be exposed to the outside world. By that we mean such exported functions can be accessed from HTML. The sample code below shows what a controller may look like:

    ctrl.extFunction = function()  {
      // this function is visible outside of the controller
    };

    function  intFunction()  {
      // this function is only visible inside the controller.
    };

A block controller will not be very useful if it cannot be accessed from HTML. However, there are two issues make it not as simple as it seems to be. First, the same block can be instantiated multiple times in the same page so block controllers cannot be assigned with static names. Secondly, blocks can be dynamically embedded or reloaded into a page so their associated controllers will be dynamically loaded and assigned names. Due to the above reasons, it's just not possible to know the variable name of a block controller at the time when we're coding HTML. To solve this problem, coServ uses a 'ctrl' variable to point to the controller. The following HTML code snippet shows that:

    <a href="..." onclick="<%=ctrl%>.doClick();">this is a link</a>

Also due to the fact that there may be more than one block instance on the same page, it's better not to access DOM elements directly using getElementById() or jQuery's selector functions. Otherwise, you cannot be sure which block elements you're picking up. To the solution, coServ provides a ctrl.sel('css selectors') method to get DOM elements within a block.

### The Content Model
A block can be a static one. In that case, it does not need a content model. If a block could generate contents, there are two possible ways to do that on coServ: getting contents from a local node module or from the COIMOTION API services. If contents are coming from COIMOTION, you just need to specify the endpoint in the 'siteURI.json' file. coServ knows how to pull data from COIMOTION and the whole process can be transparent to you.

If you want to build your own data model, you can write a node.js module to do that. In a block module, you can query DB of your choice (let it be mySQL, MongoDB or Redis) or pull data from other servers. You can have the full power of node.js to do whatever you want to generate contents for a block.

That being said, it's better to start with a simple example to explain how to build our own data model for a block. In most websites, there is a copyright claim in the foot note. The copyright claim may look like the following:

    &copy; 2010 ~ 2014 Foo Inc.

As you can see, the valid years have to be updated for every new year to come. To solve the little problem, you can write a little node module like the following:

    exports.run = function(inData, callback)  {
      var  data = {
               thisYear: new Date().getFullYear()
           };
      return {errCode: 0, 
              message: ‘ok’, 
              value: data} );
    };

In the HTML template, you can do:

    <div>&copy; 2010 ~ <%=value.thisYear %> Foo Inc.</div>

With that, coServ will keep your copyright claim updated.