## Welcome to the coServ wiki!

From simple websites with a few static pages to really complicated web applications which integrate multiple DB along with other web servers, all these can be done effectively using coServ. If you think express.js is getting bloated and want to spend more time on your own project instead of learning platforms, then coServ is your choice.

The following is a simple guide to show you how to build a website on coServ.

### Let's Just Do It
Assuming you've installed node.js, this is how you can install coServ:

    > npm install coserv

Once it's done, you'll find the 'node_module/coServ' directory. Change to that directory and enter the following command:

    > node cli/addSite.js hello

That will create a website code named 'hello', and assign the IP address '127.0.0.1' to that website. Now you can start the coServ server and see what the website looks like. To start coServ:

    >  node coServ.js

In your browser, enter the 'http://127.0.0.1:8080" address and you should see the home page of the 'hello' website.

### A Simple Test
The home page does nothing but saying hello. We'll add something to it. First use whatever editor you prefer to open the 'www/themes/hello/blocks/views/index/index.html' file. Right now it only has one line of code, and we can add another to make it as the following:

    <h2>Hello World!</h2>
    <div>URL of this page is：<%=bi.uri%></div>

Reload the page and you'll see the URL of the page is shown. Syntax of the template engine used on coServ is very similar to EJS (check [README](https://github.com/coimotion/coServ) for more info about the coServ template engine). You can try a few more experiments to get yourself familiar with coServ. When you have enough fun, you can proceed to know more about coServ.

### Add A Page
We'll add a new page 'count' to our 'hello' website. The source code should be saved in the 'www/themes/hello/blocks/views/count' directory. We also need to add a entry to the 'www/themes/hello/siteURI.json' file so coServ would recognize this new page. To do this manually is a bit tedious, so coServ provides us some tools. You can use the following command to add a new page 'count' to the 'hello' website:

    > node cli/addPage.js hello count

With that, a new file 'www/themes/hello/blocks/views/count/count.html' is created and a new entry is added to the 'www/themes/hello/siteURI.json'. You're encouraged to check those files to see what have happened.

Now we'll add some contents to the new page. Nothing fancy, just to print 1 ~ 10 on the page. Use your preferred editor to edit 'www/themes/hello/blocks/views/count/count.html':

    <div>Let's count 1 to 10：</div>
    <div>
        <% for (var i = 1; i <= 10; i++)  { %>
            <%= i %>&nbsp;
        <% } %>
    </div>

Enter the address '127.0.0.1:8080/count' to your browser and see what happen. 

We've just built a simple website on coServ. You can check other articles and learn how to unleash the power of coServ.