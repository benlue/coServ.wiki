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

Assuming you have two blocks 'news/list' and 'news/view'. The 'news/list' block can retrieve the latest news and display them as a nice-looking list. The 'news/view' block will display a news item. Using the page layout shown above, you can assign the 'news/list' block to the left region and the 'news/view' block to the main region.  