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

