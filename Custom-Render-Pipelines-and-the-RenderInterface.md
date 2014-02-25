### What are render pipelines?
In xml3d.js a render pipeline is a container for one or more render passes that are typically rendered in a fixed order. A render pass may draw objects to the screen, draw a post processing effect, or can even be used to perform pre-processing steps, such as pre-render frustum culling, without actually drawing anything. They can be used to complement the internal rendering pass or to replace it entirely, giving the user full control over how the scene is rendered.

### RenderInterface
xml3d.js provides a RenderInterface object to define and use render pipelines, as well as set various rendering options. Each XML3D element provides its own RenderInterface and any changes made to it are specific to that XML3D element:

`var renderInterface = document.getElementById("myXml3dElement").getRenderInterface();`

A RenderInterface currently provides the following members and functions:
* scene - The scene tree including all lights, groups, views and meshes as they are defined in the DOM. 
* context - An XML3D context object, which provides access to the WebGL rendering context and several helpful services.
* getRenderPipeline - Returns the current render pipeline. Initially this will be the internal ForwardRenderPipeline.
* setRenderPipeline - Accepts a custom render pipeline to be used for drawing the scene in all subsequent frames.

### Defining a custom render pipeline
Render pipelines should be defined using the following interface:

```js
var MyRenderPipeline = function(renderInterface) {
    XML3D.webgl.RenderPipeline.call(this, renderInterface);
    // Constructor logic 
};
XML3D.createClass(MyRenderPipeline, webgl.RenderPipeline);
XML3D.extend(MyRenderPipeline.prototype, {
   init : function() {
       // Intialization code (eg. building render targets, render passes, etc.) goes here
       var screenTarget = this.renderInterface.context.canvasTarget;
       var aRenderPass = new CustomRenderPass(renderInterface, screenTarget);
       this.addRenderPass(aRenderPass);
   },
   render : function(scene) {
      // Any per-frame pre-rendering operations can be performed here, before any passes are rendered

      // The base render function simply calls .render() on all render passes
      XML3D.webgl.RenderPipeline.prototype.render.call(this, scene);

      // Any post-rendering operations can be performed here, after all passes have been rendered
   }
});
```
The RenderInterface should be passed as a constructor argument to enable access to the scene and the WebGL context. After the render pipeline has been defined an instance of it can be created and passed to the RenderInterface object:

```js
var customPipeline;
var defaultPipeline;
var renderInterface;
function createCustomPipeline() {
    var xml3dElement = document.getElementById("myXml3dElement");
    renderInterface = xml3dElement.getRenderInterface();

    // The default pipeline can be stored to allow toggling the custom pipeline on and off later
    defaultPipeline = renderInterface.getRenderPipeline();

    customPipeline = new MyRenderPipeline(renderInterface);
    customPipeline.init();
};

function toggleCustomPipeline() {
    renderInterface.setRenderPipeline(customPipeline);
}

function toggleDefaultPipeline() {
    renderInterface.setRenderPipeline(defaultPipeline);
}
```

### Creating render passes

Render pipeline can (and should) hold one or more render passes. A render pass typically draws to a single output render target, while optionally taking other render targets as inputs. A simple render pass taking no extra input parameters can be defined like so:

```
var CustomRenderPass = function (renderInterface, output, opt) {
    XML3D.webgl.BaseRenderPass.call(this, renderInterface, output, opt);
}
XML3D.createClass(CustomRenderPass, webgl.BaseRenderPass);
XML3D.extend(CustomRenderPass.prototype, {
    init : function() {
        // Initialization code (eg. create shaders or full screen quad geometry)
    },
    render : function(scene) {
        var glContext = this.renderInterface.context.gl;
        var objectsToDraw = scene.ready;
        // All the code necessary to draw the desired output to the output buffer should be included here
    }
});
```


