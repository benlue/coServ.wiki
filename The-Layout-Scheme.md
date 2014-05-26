### Page, Regions And Blocks

Page layout is greatly simplified on coServ by breaking a whole page into regions and blocks. A region is like a container, and it can contain sub-regions or blocks. Regions help developers to work on a smaller area at a time.

A block is a functional unit. By 'functional unit' we mean a block can have business logics associated with it, and a block can interact with users. A typical block would retrieve data from a database and render those retrieved data as HTML.

The hierarchy is like: page --> regions  -> blocks.

### How They Fit Together
You can create a page layout which is made of regions. In each region, you can throw in any contents (blocks) as you wish. Assuming you want to make a page for latest news. Below is what you could do on coServ:

    +----------------------------------+
    | +------------------------------+ |
    | |         Head Region          | |
    | +------------------------------+ |
    | +---+  +-----------------------+ |
    | | L |  |                       | |
    | | e |  |                       | |
    | | f |  |                       | |
    | | t |  |         Main          | |
    | |   |  |                       | |
    | | R |  |        Region         | |
    | | e |  |                       | |
    | | g |  |                       | |
    | | i |  |                       | |
    | | o |  |                       | |
    | | n |  |                       | |
    | +---+  +-----------------------+ |
    +----------------------------------+

Assuming you have two blocks: 'news/list' and 'news/view'. The 'news/list' block can retrieve the latest news and display them as a nice-looking list. The 'news/view' block will display a news item. Using the page layout shown above, you can assign the 'news/list' block to the left region and the 'news/view' block to the main region, and you got a page.

The good thing is the page layout can be used for other pages as well. You can put a blog list into the left region and the blog view in the main region, and you have a page for blog. Put a product list into the left region and the product view in the main region, and you have a product page. In other words, a page layout can be reused again and agin as long as you see it fits.

The 're-use' game can be played on regions and blocks as well. In the following section, we'll show how that can be done.

### Show Me Some Codes
Let's use the demo site bundled in the coServ distribution for example. Look for its default page layout (www/themes/index/layout/default/page.html). This page.html file makes up the skeleton of every page in the demo site. Let's print out the body part of this page:

    <body>
    	<div id="pgContainer">
      	    <div id="pgHead"><% region('./head'); %></div>
      	    <div id="pgLeft"><% region('./left'); %></div>
      	    <div id="pgContent"><% block(); %></div>
      	    <div id="pgFooter"></div>
    	</div>
    </body>

There are four regions (head, left, main and footer) in a page. The code:

    <% region('./head'); %>

It means a region with its definition located in the './head' directory (www/themes/index/layout/default/head) will be included. Blocks are included in a similar way:

    <% block(); %>

Unlike the 'region' example, the above directive does not have any input parameter. If no input is specified, it will be default to the page URL.

### Defining Regions And Blocks
Regions are no more than a HTML fragment. You can use a HTML file (required) and a CSS file (optional) to define a region. It's quite straight forward so we won't explain no more. Just to note that, both files are not really HTML or CSS files. They are templates (using the EJS syntax) so you have more design power when making regions.

Regions only have views, but blocks have also controllers and models. Therefore, defining a block required a few more files: HTML, CSS, Javascript, a include file and a language resource bundle. You can use up to 5 files to define a block, but in most cases you'd need just 2 or 3 of them.

The HTML and CSS templates make up the 'view' of a block while the Javascript template implements the controller of a block. You can use a include file to include CSS and/or Javascript files which are not specified in the page layout (if you have already include CSS/Js files in the page layout, you DON'T have to include them here again). Below is an include file example:

    http://netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css
    /shared/js/lib/jquery-1.10.2.min.js
    http://netdna.bootstrapcdn.com/bootstrap/3.1.1/js/bootstrap.min.js
    /shared/js/wFront.js

coServ will wrap the Javascript code to an OO style, and the controller is given a name 'ctrl'. You can treat a block controller very much like a node.js module. Below is an example:

    ctrl.startup = function()  {
        // this function will be called when the block is loaded and rendered
        // you can take the chance to initialize the block.
    };

    ctrl.foo = function()  {
        // this is a customized function. You can make as many customized functions as you need.
    };

    // unlike node.js, exports is not needed here.

You can call methods in a block controller from a block view (HTML) as the following:

    <a href="..." onclick="<%=ctrl%>.foo();">Hello There<a>

More examples can be found in the example sites ('demoApp' and 'index') that come with the package. If you have read the "[The coServ file structure](https://github.com/coimotion/coServ/wiki/The-File-Structure)" page, you'll know where to find them.