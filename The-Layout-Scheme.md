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

It means a region with its definition located in the './head' directory will be included. Blocks are included in a similar way:

    <% block(); %>

Unlike the 'region' example, the above directive does not have any input parameter. If no input is specified, it will be default to the page URL.