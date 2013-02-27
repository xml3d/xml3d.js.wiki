## Introduction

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



