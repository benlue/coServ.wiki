A single coServ server can host multiple websites, and files of websites are all stored under the 'www' directory. Take a look at the 'www' directory, you should find three items as:

    www
     +-- [cont]
     +-- [themes]
     +-- sites.json

Static contents such as images, commonly used Javascript libraries and css files are stored in the 'cont' directory. The 'themes' directory contains web design files for each website, and the 'sites.json' file carries some basic information about every website hosted on a coServ server.

### The 'sites.json' File
Below is a 'sites.json' sample:

    {
       "www.foo.com" : {"caCode": "index",
                                  "title": "The Official Website of XXX",
                                  "validFrom": "",
                                  "validTo":"",
                                  "locale": "en",
                                  "home": "/index"
		       }
    }

For every website hosted on coServ, there is an entry in the 'sites.json' file. The key of each entry is the domain name of the website. coServ uses those keys to decide which incoming request goes to which website. The 'caCode' property will be matched to a directory under the 'themes' directory which we'll talk about later.

### The 'themes' Directory
The 'themes' directory would look something like the following:

    themes
      +-- [site_A]
      +-- [site_B]
      +-- ...
      +-- [shared]

Every website hosted on coServ will have a sub-directory under the 'themes' directory. The sub-directory name should match the 'caCode' property specified in the sites.json file. The 'shared' directory is not for a particular website. It contains design files of shared 'blocks' which can be used by all websites. 

#### Website Directories
Now it's time to look at the website directories under 'themes'. Below is a simplified diagram showing what are inside a website directory:

    themes
      +-- [site_A]
        +-- [blocks]
          +-- [modules]
          +-- [views]
        +-- [layout]
          +-- [default]
          +-- [more_layout]
        +-- layoutMap.json
        +-- siteURI.json

The 'blocks' directory contains design files for every block used in a website. The so-called 'design files' could include a node.js module which implements the model part of a block, and a bundle of HTML, CSS, Javascript, and other files to make up the view and controller of a block. The node module is stored in the 'modules' directory while other design files are stored in the 'views' directory.

The 'layout' directory contains the page layout design files. There will be at least a 'default' subdirectory below it, because every website should at least have a layout scheme and that layout scheme is named as 'default'. It's possible (and quite common) to have multiple layout schemes for a website, and each layout scheme should have its own directory under the 'layout' directory.

The 'layoutMap.json' file specifies which page layout will be applied for web pages, and the 'siteURI.json' file describes all the valid web pages of a website.

### The 'cont' Directory
Structures of the 'cont' directory is similar to the 'themes' directory. It also consists of a 'shared' directory and dedicated directories for each website. 