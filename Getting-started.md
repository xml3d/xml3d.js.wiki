## Requirements

xml3d.js runs on [any browser with WebGL support](https://github.com/xml3d/xml3d.js/wiki/Browsers-that-support-XML3D).

## Enable XML3D

To make XML3D work, all you need to do is **include the xml3d.js library in your HTML or XHTML document**.

Just make sure, that you **include xml3d.js as the very first js library** in your document, like so:

```xml
<!doctype html>
<html>
<head>
    <!-- Your usual header stuff, but NO <script> -->
    <script src="http://www.xml3d.org/xml3d/script/xml3d.js"></script>
    <!-- Other <script> tags -->
</head>
```
We also have a [Gist for xml3d.js boilerplate code](https://gist.github.com/lachsen/7301988).

**Important things to remember**: 
* Always add the xml3d.js library first for all JavaScript libraries! (Yes, even before jquery.) 
* All XML3D elements, including the <xml3d> element currently only support '''inline style properties''' with the style attribute

## Write XML3D 

XML3D is an extension to **HTML**. It defines a small set of elements that allow you to add 3D content inside your web document.

To work with XML3D, you need to understand the set of __XML3D elements__. 
Good news: there are only few of them. Currently _less than 20_.

### Here some options on how to learn XML3D:

* Tutorial: [[The Basics of XML3D]]
* Browse our [XML3D examples](http://xml3d.github.com/xml3d-examples/) and look at the source code
* Read the [specification](http://www.xml3d.org/xml3d/specification/current/)


## Using Camera Controller

If a standard navigation mode is sufficient for your web application, you can include the camera controller that comes with xml3d.js:
```xml
    <script src="http://www.xml3d.org/xml3d/script/xml3d.js"></script>
    <script src="http://www.xml3d.org/xml3d/script/tools/camera.js"></script>
```

## 