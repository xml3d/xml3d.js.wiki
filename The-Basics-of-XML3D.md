## Introduction

This is a tutorial that leads you through the basics of XML3D.
What we will cover:

* 3D geometry
* Viewports
* Transform Hierarchy
* Surface appearance
* Light sources

Requirements of this tutorial:

* Basic understanding of HTML, CSS and JavaScript


## Provide correct XHTML

XML3D via xml3d.js currently only works in XHTML documents. So the first step is to make sure you provide correct XHTML:
 
* Start your web document with ```<?xml version="1.0" encoding="UTF-8"?>```, followed by ```<html xmlns="http://www.w3.org/1999/xhtml">```
* For static files: use the _.xhtml_ file extension
* For dynamic files created by a server: send the files with the MIME-type application/xhtml+xml

## First steps

XML3D is an extension to **HTML**. Just as you write HTML for _text and images_ like so:

```html
<p>
   This is some generic paragraph <span>with a twist</span>
   <img src="yayColors.png" alt="and an image" />
</p>
```

You can write XML3D for _3D content_:

```xml
<p>Following this paragraphs we will break the second dimension!</p>
<xml3d xmlns="http://www.xml3d.org/2009/xml3d" >
   <mesh src="yayVertices.xml" />
</xml3d>
<p>... did you see it?</p>
```

### About XML3D inside of XHTML:

1. All XML3D elements inside of XHTML use the _http://www.xml3d.org/2009/xml3d_ namespace
1. All 3D content is declared inside an ```<xml3d>``` element, which defines the canvas through which the 3D scene is displayed.
1. The ```<xml3d>``` element is displayed as an inline-block element like ```<canvas>``` and can be styled exactly the same way.

## Displaying our first mesh

We have already established, that all our 3D content is placed inside an ```<xml3d>``` element, so let's start with that:

```xml
<xml3d xmlns="http://www.xml3d.org/2009/xml3d" >
  <!-- Incomming 3D! -->
</xml3d>
```

To add some 3D geometry to our scene, we use the ```<mesh>``` element.
Just as with ```<img>```, the ```<mesh>``` element links an external file containing the 3D geometry data.
Here is one of these files for the good ol' teapot:
[teapot.json](http://xml3d.org/?wpdmact=process&did=NS5ob3RsaW5r)

Including the mesh is now fairly simple:

```xml
<xml3d xmlns="http://www.xml3d.org/2009/xml3d" >
  <mesh src="resource/teapot.json" />
</xml3d>
```

An this is what we get:

INSERT PICTURE

So where's the teapot? there is just a red square on the top!

Here is, where 3D get's a bit complicated: You teapot __is__ there, it's just that it's scale and position relative to your __viewpoint__ is rather badly chosen. 

__Why is that?__

* the XML3D viewpoint by default is set at the origin of 3D space (x=y=z=0), looking at direction (0,0, -1), so in negative z direction.
* most meshes tend to be places around the origin as well 

So consequently: __our viewpoint is right next to the surface to the mesh__.

Let's change the viewpoint to get some distance to the object. XML3D provides the ```<view>``` element to define the viewpoint of the scene:

```xml
<xml3d xmlns="http://www.xml3d.org/2009/xml3d" class="xml3d">
  <view position="0 0 100" />
  <mesh src="resource/teapot.xml#mesh" />
</xml3d>
```

Since our viewpoint looks into the direction (0,0,-1), we move along the z coordinate to get some distance, thus the new position (0,0,100).

Now we get this:

INSERT PICTURE

Now we start to recognize our teapot, but it's still a bit high up, not quite inside the center.
We could now simplt move the viewpoint up a bit again. However, thanks to relativity, there is a second option: Let's move the mesh instead.

In order to move the mesh, we first have to wrap it inside a ```<group>``` element. The group element can enclose multiple ```<mesh>``` and other ```<group>``` elements and _transform_ all of it's content.

To declare the transformation, we simply use  __CSS 3D Transformations__ :

```xml
<xml3d xmlns="http://www.xml3d.org/2009/xml3d" class="xml3d">
  <view position="0 0 100" />
  <group  style="transform: translate3d(0px,-20px, 0px)" >
    <mesh src="resource/teapot.xml#mesh" />
  </group>
</xml3d>
```

## A change of perspective: ```<view>```

TODO: Write section

## Let's make a tree of meshes: ```<group>``` and ```<transform>```

TODO: Write section

## Enough with those monotone colors: ```<light>``` and ```<shader>```

TODO: Write section