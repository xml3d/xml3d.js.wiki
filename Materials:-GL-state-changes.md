As of XML3D 5.2 materials can change the WebGL state during rendering. This can be used to fine tune how objects are drawn, for example to turn off depth testing or change the blending mode used. These states are changed immediately before drawing of the objects using that material begins and are changed back to the default values immediately after drawing ends.

You can set the value of one of these states using a `<string>` element like you would any other material property:

```html
<material model="urn:xml3d:material:phong">
   <float3 name="diffuseColor">0 1 0</float3>
   <string name="gl-depthTest">false</string>
   <string name="gl-blendEquationSeparate">FUNC_ADD FUNC_SUBTRACT</string>
</material>
```

This material would disable depth testing and change the blend equations used for all objects that use this material. Note that the values should exactly match those in the regular WebGL call and properties that expect multiple values (like blendEquationSeparate) should separate these values with a space. Currently the following properties are supported:

<table>
          <tbody>
          <tr>
              <th>Name</th>
              <th>Default</th>
              <th>Equivalent WebGL call</th>
          </tr>
          <tr>
              <td>gl-blend</td>
              <td>false</td>
              <td><code>gl.enable(gl.BLEND)</code> or <code>gl.disable(gl.BLEND)</code></td>
          </tr>
          <tr>
              <td>gl-blendEquationSeparate</td>
              <td>FUNC_ADD FUNC_ADD</td>
              <td><code>gl.blendEquationSeparate</code></td>
          </tr>
          <tr>
              <td>gl-blendFuncSeparate</td>
              <td>SRC_ALPHA ONE_MINUS_SRC_ALPHA</td>
              <td><code>gl.blendFuncSeparate</code></td>
          </tr>
          <tr>
              <td>gl-colorMask</td>
              <td>true true true true</td>
              <td><code>gl.colorMask</code></td>
          </tr>
          <tr>
              <td>gl-cullFace</td>
              <td>true</td>
              <td><code>gl.enable(gl.CULL_FACE)</code> or <code>gl.disable(gl.CULL_FACE)</code></td>
          </tr>
          <tr>
              <td>gl-cullFaceMode</td>
              <td>BACK</td>
              <td><code>gl.cullFace</code></td>
          </tr>
          <tr>
              <td>gl-depthFunc</td>
              <td>LESS</td>
              <td><code>gl.depthFunc</code></td>
          </tr>
          <tr>
              <td>gl-depthMask</td>
              <td>true</td>
              <td><code>gl.depthMask</code></td>
          </tr>
          <tr>
              <td>gl-depthTest</td>
              <td>true</td>
              <td><code>gl.enable(gl.DEPTH_TEST)</code> or <code>gl.disable(gl.DEPTH_TEST)</code></td>
          </tr>
          <tr>
              <td>gl-scissor</td>
              <td>0 0 10 10</td>
              <td><code>gl.scissor</code></td>
          </tr>
          <tr>
              <td>gl-scissorTest</td>
              <td>false</td>
              <td><code>gl.enable(gl.SCISSOR_TEST)</code> or <code>gl.disable(gl.SCISSOR_TEST)</code></td>
          </tr>
          </tbody>
      </table>

For more information about the supported values for each state see the documentation for the equivalent function call in the <a href="https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext">WebGLRenderingContext</a> object.

We also have [this small example](http://xml3d.github.io/xml3d-examples/examples/glstate/index.html) of a scene that turns on scissor testing for some objects to draw them only in a small area of the screen.