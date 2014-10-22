## Welcome to the coServ wiki!

From simple websites with a few static pages to really complicated web applications which may integrate multiple datasources, all these can be done effectively with coServ. If you prefer spending time on your project rather than trying to harness platforms, then coServ is your choice.

The following is a simple guide showing how to build a website on coServ.

### Let's Just Do It
Assuming you've installed coServ, you can look for the 'node_module/coServ' directory. Change to that directory and enter the following command:

    > node cli/addSite.js hello

That will create a website code named 'hello', and assign the IP address '127.0.0.1' to that website. If you want to create a website with a domain, you can try this:

    > node cli/addSite.js hello www.mydomain.com

Now you can start the coServ server and see what the website looks like. To start coServ, run

    >  node coServ

In your browser, enter the 'http://127.0.0.1:8080" URL and you should see the home page of the 'hello' website.

### A Simple Test
The home page contains nothing but 'hello'. We'll add something to it. First, use your preferred editor to open up the 'www/themes/hello/blocks/views/index/index.html' file. The file only has one line of code, and we can add another to make it look like the following:

    <h2>Hello World!</h2>
    <div>URL of this page is：<%=bi.uri%></div>

Reload the page and you'll see the URL of the page is shown. Syntax of the coServ template engine is very much the same as EJS (check [README](https://github.com/coimotion/coServ) for more details about the coServ template engine). You can try a few more tweaks to get yourself familiar with coServ. When you have enough, you can proceed to add pages to your sample website.

### Add A Page
We'll add a new page 'count' to our 'hello' website. The source code should be saved in the 'www/themes/hello/blocks/views/count' directory. We also need to add a entry to the 'www/themes/hello/siteURI.json' file so coServ would recognize this new page. To do this manually is a bit tedious, so coServ provides us command line tools. You can use the following command to add a new page 'count' to the 'hello' website:

    > node cli/addPage.js hello count

With that, a new file 'www/themes/hello/blocks/views/count/count.html' is created and a new entry is added to 'www/themes/hello/siteURI.json'. You're encouraged to check those files to see what have happened.

Now we'll add some contents to the new page. Nothing fancy, just to print 1 ~ 10 on the page. Use your preferred editor to edit 'www/themes/hello/blocks/views/count/count.html':

    <div>Let's count 1 to 10：</div>
    <div>
        <% for (var i = 1; i <= 10; i++)  { %>
            <%= i %>&nbsp;
        <% } %>
    </div>

Enter the address '127.0.0.1:8080/count' on your browser too see the result.

### Learning More
We've just done a simple introduction to coServ. It's the very beginning and coServ has a lot more to offer. If you want to know how coServ simplifies page layout, you can refer to [this](https://github.com/coimotion/coServ/wiki/Layout-Scheme). If you want to know how your website related files are organized in coServ, you may want to check the [file structure](https://github.com/coimotion/coServ/wiki/File-Structure) article. To know how easy web app development can be, [the magical blocks](https://github.com/coimotion/coServ/wiki/The-Magical-Blocks) is a good one to read. Finally, if you want to know how CSS templates can dramatically change the way you design and manage CSS, you certainly don't want to miss [JASS](https://github.com/coimotion/coServ/wiki/JASS:-Just-Awesome-Style-Sheet).