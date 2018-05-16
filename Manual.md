# Manual

Starting to use GlassesJS is much easier than you think and will only take 5 minutes to master it if you already know JavaScript.

## Understanding GlassesJS
GlassesJS uses a file type named ```sjs``` which stands for ```Server Side JavaScript```. These files are in charge of handling dynamic requests and other codes that will be processed server side with a exclusive GlassesJS syntax.

SJS files can include both HTML, CSS or even JavaScript to be sent to browser withing the HTTP respond or a piece of JavaScript to be handled by GlassesJS server side.

Other files like HTML, CSS, JS, ... which are supposed to be handled by browser will be sent to client as an HTTP respond with a proper header and MIME type of that file.

The default file that is loaded by GlassesJS is default.sjs ( can be changed in config.config file, see [Configure](https://github.com/AdnanBabakan/GlassesJS/wiki/Configure) ).

## Accessing pages
Pages are loaded in GlasseJS like other web servers from defined folder which is public_html by default ( can be changed in config.config file, see [Configure](https://github.com/AdnanBabakan/GlassesJS/wiki/Configure) ).

Lets have the structure below as our example:
```
publci_html
│   default.sjs
│
└───acc
        picture.jpg
```
The ```default.sjs``` file can be loaded just by entering your server address/ip as it's your default page or by entering address like: ```[ADDRESS/IP]/default.sjs```.

The ```picture.jpg``` file which is in ```acc``` folder can be access by: ```[ADDRESS/IP]/acc/picture.jpg```

Files are served dynamically which means every change you make to your files in public_html (CA) are live an there is no need to restart the server.

# Server Side JavaScript Tag
What ever you code in a SJS file will be same as if it is an HTML file except of some codes that will help you run your codes server side which won't be visible in browser since they has been processed back in the server.

The main syntax of SJS codes are like HTML script tag with a little difference.
```html
<script run>
    echo("Hello Word");
</script>
```
The upper code will show a simple string of "Hello Word". It's just a simple JavaScript syntax but using a "run" attribute in it's tag.

Also you can have your codes between ```<%run``` and ```%>``` which the upper code using these codes will look live below:
```
<%run
    echo("Hello Word");
%>
```

Some functions are built-in and they are not native JavaScript functions, also GJS will help you with some cases using a new syntax.

_**Caution: Only codes between ```<script run></script>``` and ```<%run %>``` in a SJS file will be handled back in the server and other JavaScript codes will be shown in browser since it has been sent along with HTTP respond.**_

Now that you know how to write your server codes in SJS files head to the next page to see other tools that GJS provies you.