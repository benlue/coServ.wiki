## SASS Is Awesome, but What If I'm Not A Ruby Guy
Rails has been quite popular among web developers recently. One of Rails' many features appealing even to non-Ruby developers is its CSS pre-processor called SASS. SASS is especially useful when you have to deal with really large CSS setup.

Given that, SASS is quite foreign to node.js developers. The SASS source file has to be compiled on Rails and if you're not using Rails you may want to use tools like Grunt to make this compiling thing less painful.

## JASS To The Rescue
The adaption rate of node.js has been fascinating. Within a few years since node's debut, numerous software features have been implemented in various node.js modules. As a result, it's a bit surprised to know in node's kingdom there is not something like SASS yet.

So we're inspired to implement a SASS like tool in node (hey, how can we have not such a thing in node?), but simply clone SASS on node is not our goal. There are some areas we want to improve:

* Keep the CSS syntax intact so most CSS/Javascript developers can understand it right away.
* The tool has to be implemented in node.js and it needs to be as light-weight as possible.
* Is possible, make it more flexible and powerful than SASS.

Here is the idea. We know CSS rules are composed of selectors and properties, and CSS properties bundled in a CSS rule are not that different from a Javascript object. If we can use Javascript objects to represent CSS properties, we have a powerful tool to harness CSS. What is more, **coServ** (the amazing web framework which supports JASS) allows you to embed Javascript code in CSS (using a syntax similar to EJS). By combing these two, we come up with a very powerful CSS pre-processor. To honor what SASS have achieved, we call this tool JASS (Just Awesome Style Sheet). Below are some comparisons between SASS and JASS.

## JASS vs SASS
We'll use examples from the [sass-lang](http://sass-lang.com/guide) web site and see how JASS can achieve the same feature as SASS (or maybe more).

### Variables
Below are how variables used in SASS:

    $font-stack:    Helvetica, sans-serif
    $primary-color: #333

    body
      font: 100% $font-stack
      color: $primary-color

In JASS, you can do it this way:

    <%
    var  fontStack = 'Helvetica, sans-serif',
         primaryColor = '#333'; 
    %>

    body {
      font: <%= fontStack %>;
      color: <%= primaryColor %>;
    }

Except for embedded Javascript codes (enclosed in &lt;% and %&gt;), JASS is essentially CSS. With the powerful Javascript a hand, we can further rewrite the above example in a more intuitive way:

    <% var  fontp = {font: 'Helvetica, sans-serif', color: '#333'}; %>

    body {
      <%= jass.p(fontp); %>
    }

_jass.p()_ is a built-in function in JASS. That function can print out a Javascript object in the CSS format (instead of the JSON format).

### Nesting
The [sass-lang](http://sass-lang.com/guide) website has something like the following:

    nav
      ul
        margin: 0
        padding: 0
        list-style: none

      li
        display: inline-block

It does make multiple CSS rules of the same ancestor selector more readable. Below is how JASS deal with the same situation:

    <%
      var  rTop = jass.r('nav'),
           r_ul = jass.r('ul', {margin: 0, padding: 0, 'list-style': 'none'}),
           r_li = jass.r('li', {display: 'inline-block'});
      rTop.add( [r_ul, r_li] );
    %>
    <%= rTop.toString(); %>

The _jass.r()_ function is used to created CSS rules. In the above example, three rules are created with _rTop_ being the ancestor while both _r_ul_ and _r_li_ are appended to _rTop_ as its decedents. Lastly, we use _rTop.toString()_ to get the CSS output.

At the first glance, it seems the JASS expressions are not as clean as the SASS counterpart. However, the JASS expression give you more power to manipulate CSS rules. For example, you can reuse the _r_ul_ rule.

There are more appealing reasons to favor the JASS expression. Let's again take the above example. If _r_ul_ and _r_li_ have some CSS properties in common, those shared properties can be specified in the ancestor rule (_rTOP_) as the following:

    <%
      var  rTop = jass.r('nav', {margin: 0}),
           r_ul = jass.r('ul', {'list-style': 'none'}),
           r_li = jass.r('li', {display: 'inline-block'});
      rTop.add( [r_ul, r_li] );
    %>
    <%= rTop.toString(); %>

Both _r_ul and _r_li_ will have the 'margin: 0' property inherited from the _rTop_ rule.

### Import
The capability to import CSS files can help us to refactor and organize our CSS art work. Below is how SASS does that:

    @import reset

JASS has something similar:

    <% import('reset.css'); %>

### Mixins
The SASS mixins is a bit like functions. The following example is taken from the [sass-lang](http://sass-lang.com/guide) website:

    =border-radius($radius)
      -webkit-border-radius: $radius
      -moz-border-radius:    $radius
      -ms-border-radius:     $radius
      border-radius:         $radius

    .box
      +border-radius(10px)

In JASS, we can use Javascript functions to achieve the same thing:

    <%
      function borderRadius(radius)  {
        return  {
          '-webkit-border-radius': radius,
          '-moz-border-radius': radius,
          '-ms-border-radius': radius,
          'border-radius': radius
        };
      };
    %>

    .box { <%= jass.p( borderRadius('10px') ); %>}

Except for the embedded Javascript code, it's essentially CSS. JASS does not introduce any new construct to change the CSS syntax. If you know CSS and Javascript, you can read the code.

### Extend
With SASS, a CSS rule can inherit properties from the other CSS rules like the following:

    .message
          border: 1px solid #ccc
          padding: 10px
          color: #333

    .success
          @extend .message
          border-color: green

If we want to be exact, it's the CSS properties instead of the whole CSS rule being inherited (copied). In JASS, you can make that point clear:

    <%
      var  msgProp = {
          border: '1px solid #ccc',
          padding: '10px',
          color: '#333'
      };
    %>

    .message { <%= jass.p(msgProp); %> }
    .success {
         <%= jass.p(msgProp); %>
         border-color: green;
    }


### Operator
Because JASS allow developers to embed Javascript code in CSS, developers have the full power of Javascript in hands. Not just operators, you have whole Javascript to play with.

## Make Things Tidier
The $ sign is equivalent to _jass_. So you can simply do:

    <%= $.p(cssProp) %>

It's the same as:

    <%= jass.p(cssProp) %>

## How To Use JASS
Starting from coServ 0.9.0, JASS becomes one of the basic features of coServ. There are no installation or setup needed. So just try and play, and see how you can put CSS under control using JASS.