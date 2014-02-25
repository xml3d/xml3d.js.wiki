### What are RenderTrees?
In xml3d.js a RenderTree is a container for one or more RenderPasses that are typically rendered in a fixed hierarchy. A RenderPass may draw objects to the screen, draw a post processing effect, or can even be used to perform pre-processing steps, such as pre-render frustum culling, without actually drawing anything. They can be used to complement the internal rendering pass or to replace it entirely, giving the user full control over how the scene is rendered.

### RenderInterface
xml3d.js provides a RenderInterface object to define and use render pipelines, as well as set various rendering options. Each XML3D element provides its own RenderInterface and any changes made to it are specific to that XML3D element:

`var renderInterface = document.getElementById("myXml3dElement").getRenderInterface();`

A RenderInterface currently provides the following members and functions:
* scene - The scene tree including all lights, groups, views and meshes as they are defined in the DOM. 
* context - An XML3D context object, which provides access to the WebGL rendering context and several helpful services.
* getRenderTree - Returns the current render pipeline. Initially this will be the internal ForwardRenderTree.
* setRenderTree - Accepts a custom render pipeline to be used for drawing the scene in all subsequent frames.

### Defining a custom RenderTree
RenderTrees should be defined using the following interface:

```js
var MyRenderTree = function(renderInterface) {
    XML3D.webgl.RenderTree.call(this, renderInterface);
    // Intialization code (eg. building render targets, render passes, etc.) goes here
    this.createRenderPasses();
};
XML3D.createClass(MyRenderTree , webgl.RenderTree);
XML3D.extend(MyRenderTree .prototype, {
   createRenderPasses : function() {
       var screenTarget = this.renderInterface.context.canvasTarget;
       var aRenderPass = new CustomRenderPass(renderInterface, screenTarget);
       this.addRenderPass(aRenderPass);
   },
   render : function(scene) {
      // Any per-frame pre-rendering operations can be performed here, before any passes are rendered

      // The base render function simply calls .render() on all render passes
      XML3D.webgl.RenderTree.prototype.render.call(this, scene);

      // Any post-rendering operations can be performed here, after all passes have been rendered
   }
});
```
The RenderInterface should be passed as a constructor argument to enable access to the scene and the WebGL context. After the render pipeline has been defined an instance of it can be created and passed to the RenderInterface object:

```js
var customTree;
var defaultTree;
var renderInterface;
function createCustomRenderTree() {
    var xml3dElement = document.getElementById("myXml3dElement");
    renderInterface = xml3dElement.getRenderInterface();

    // The default pipeline can be stored to allow toggling the custom pipeline on and off later
    defaultTree = renderInterface.getRenderTree();

    customTree = new MyRenderTree(renderInterface);
};

function toggleCustomRenderTree() {
    renderInterface.setRenderTree(customTree);
}

function toggleDefaultRenderTree() {
    renderInterface.setRenderTree(defaultTree);
}
```

### Creating RenderPasses

A RenderTree typically contains a root RenderPass, which is actually the _last_ RenderPass to be drawn each frame (ie. the RenderPass that draws its output to the screen). This root RenderPass may reference other RenderPasses as pre-passes which must be drawn before it. This is typically the case when a RenderPass uses the output of another RenderPass as input (eg. in a two-pass Gaussian blur). 

Lets take a look at a simple one-step RenderPass before examining a more complicated multi-pass example:

```
var CustomRenderPass = function (renderInterface, output, opt) {
    XML3D.webgl.BaseRenderPass.call(this, renderInterface, output, opt);
}
XML3D.createClass(CustomRenderPass, webgl.BaseRenderPass);
XML3D.extend(CustomRenderPass.prototype, {
    render : function(scene) {
        var glContext = this.renderInterface.context.gl;
        var objectsToDraw = scene.ready;
        // All the code necessary to draw the desired output to the output buffer should be included here
    }
});
```

Custom render passes should always "extend" the BaseRenderPass class as shown above. Each RenderPass requires an output (typically a FrameBuffer). The render() function can (and should) be overridden and should ensure that the output target is filled. 

The _opt_ parameter may contain the following members:
* inputs - A map of input names (typically the names of texture attributes in a shader) to input values. Typically these inputs would be provided by other RenderPasses, which should be registered through addPrePass during the RenderTree creation.
* id - An optional string id for this RenderPass

