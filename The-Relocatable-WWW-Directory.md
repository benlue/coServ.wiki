Remember all the design files and programs of websites (or web applications) hosted on coServ are stored in the 'www' directory inside the coServ installation? By grouping all website files in the same directory makes it easy to manage websites. It also has the benefits of not polluting the code base of coServ (and vice versa). Everything seems perfect except when you need to upgrade coServ to a newer version.

When you upgrade to a newer release of coServ, it's very likely the existing web designs will be overwritten by the coServ package. Besides, putting web files under the coServ module is not really a great idea for production situations. Don't worry, with release 0.8.9, here comes a relief.

## Relocate The WWW Directory
Obviously it's preferable to place the 'www' directory anywhere we want, and the 0.8.9 release just makes that possible. Now you can put the 'www' directory anywhere you want and just specify the path in the config.json file. For example, if the 'www' directory is located in the '/users/john/websites/www' directory, the config.json file should look like:

    {
	    "apiEngine": {
		    "host": "coimapi.tw",
		    "port": 80,
		    "method": "POST"
	    },
	    "wwwPath": "/Users/john/websites/www"
    }

That's it. It's that simple. Now you can move the 'www' directory to a place that makes most sense to you. If you have a really large collection of websites, you can even allocate a dedicated file system to store all the files in the 'www' directory and mount it to the coServ host. With the new feature, you can play with it to best fit your needs.