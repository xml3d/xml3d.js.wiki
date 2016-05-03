## Introduction

In this tutorial we'll use the Web Component support added in XML3D 5.2 to create our own HTML element that draws the bounding box of a given XML3D element. To do this we'll:

* Create the HTML template for our element
* Add Javascript logic to our element to make it interactive
* Register our new web component with XML3D
* Add an instance of it to an XML3D scene and use it to draw bounding boxes

Before we begin you may want to familiarize yourself with [Web Components](http://webcomponents.org/) and how they work. Also, some browsers don't support web components yet so you may need to use a [polyfill](http://webcomponents.org/polyfills/) alongside xml3d.js to provide the missing functionality!

## Creating the HTML Template

The first step in creating a web component is to craft an HTML `<template>`. The body of this template is what will be created inside the Shadow DOM of every instance of our custom element. In our case we'll need some XML3D elements in here that turn the bounding box of an object into an actual box of lines to be drawn by XML3D. Lets start with the template element itself:

```html
<template name="xml3d-boundingbox" target="">

</template>
```

Every template element needs to specify a `name`. This will be the tag name of our custom element and _must_ contain a hyphen (-). We also add a 'target' attribute that we'll use as one way to tell our element which XML3D object we want to see the bounding box of. 

Now lets add the XML3D elements to draw the bounding box:

```html
<template name="xml3d-boundingbox" target="">
   <material id="bboxMaterial" model="urn:xml3d:material:flat">
      <float3 name="diffuseColor">1 0 0</float3>
   </material>

   <mesh type="lines" material="#bboxMaterial">
      <data compute="position = bbox.createPositionsFromBBox(bbox)">
         <float3 name="bbox">0 0 0 0 0 0</float3>
      </data>
   </mesh>
</template>
```

Our `<material>` definition is pretty ordinary, the interesting stuff starts inside our `<mesh>` object. First, we set the `type` of the mesh to `lines`. In this mode XML3D will work its way through the list of `positions` that we supply the mesh, taking 2 points at a time and drawing a line between them. In XML3D bounding boxes are axis aligned and only have two 'points', the minimum and the maximum point, as shown below:

![](http://www.miguelcasillas.com/assets/aabbtoaabb.png)

Obviously this is not the list of positions that the `<mesh>` is expecting, so we'll need to generate that list out of the information we _do_ have: the two points. We can do this using a custom Xflow operator that takes the two points as input and generates an output called `position`, which will be the list of vertices that the `<mesh>` needs to draw the box. The operator itself is covered in another tutorial, for now lets assume that this operator was already defined and registered with XML3D.

That about does it for our template, but we're going to need some way to put the right input data into that Xflow operator (the `float3` element with name `bbox`). Remember, everything inside our template will be inside the Shadow DOM of our custom element, inaccessible from the outside. So how can we do this?

## Adding Javascript logic

