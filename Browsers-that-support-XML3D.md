xml3d.js is based on WebGL and JavaScript. Any browser that support these two technologies should work. A good compatibility table can be found [here](http://caniuse.com/#feat=webgl).

Most tested browsers are:
* Chrome on Windows, Mac OS X and Android
* Firefox on Windows, Mac OS X and Android
* Opera on Android

Brosers that are not yet supported despite claiming to support WebGL:
* Internet Explorer 11

## Issues ##

Does not work anyway? If you still get a screen saying that your browser does not support webgl, try [this WebGL test](http://get.webgl.org/). If this test is running, but xml3d.js still is not, [file an issue](https://github.com/xml3d/xml3d.js/issues). Otherwise:

* Try updating your browser to the newest version
* Try updating your graphics drivers
* There are some graphics cards and drivers that are [blacklisted](https://www.khronos.org/webgl/wiki/BlacklistsAndWhitelists). 
[How to Enable WebGL for Blocked Graphics Cards in Firefox](http://www.sitepoint.com/firefox-enable-webgl-blacklisted-graphics-card/) might help with Firefox related issues.

### Browser infos ###
You might find a good hint also on these pages (type them into the browser's location bar):

* Chrome: chrome://gpu/
* Firefox: about:support



