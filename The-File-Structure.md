A single coServ server can host multiple websites, and files of websites are all stored under the 'www' directory. Take a look at the 'www' directory, you should find three items as:

    www
     +-- [cont]
     +-- [themes]
     +-- sites.json

Static contents such as images, commonly used Javascript libraries and css files are stored in the 'cont' directory. The 'themes' directory contains web design files for each website, and the 'sites.json' file carries some basic information about every website hosted on a coServ server.

### The 'themes' Directory
The 'themes' directory would look something like the following:

    themes
      +-- [site_A]
      +-- [site_B]
      +-- ...
      +-- [shared]

Every website hosted on coServ will have a sub-directory under the 'themes' directory. The 'shared' directory is not for a particular website. It contains design files of 'blocks' which can be used by all websites. 

#### Website Directories
Now it's time to look at the website directories under the 'themes' directory. Below is a simplified diagram showing what are inside a website directory:

    themes
      +-- [site_A]
        +-- [blocks]
        +-- [layout]
        +-- layoutMap.json
        +-- siteURI.json

The 'blocks' directory contains design files for every block used in a website. The 'layout' directory contains the page layout design files. The 'layoutMap.json' file describes what page layout will be applied for each page, and finally the 'siteURI.json' file describes all the valid web addresses of a website.