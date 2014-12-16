# Textures

The `<texture>` tag specifies a texture in the XML3D scene. It may be used in `<shader>` elements, `<data>` elements and `<mesh>` elements. The  `<texture>` itself specifies the name, the wrapping parameters and the filtering parameters of the texture. 

## Pixel Source
The texture's pixel source is given by its children. Currently supported children are the HTML elements `<img>`, `<video>` and `<canvas>`.

## Wrapping parameters
| attribute | values        | default | description                                      |
|-----------|---------------|---------|--------------------------------------------------|
| wrapS     | clamp, repeat | clamp   | Sets the wrap parameter for texture coordinate s. The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter).|
| wrapT     | clamp, repeat | clamp   | Sets the wrap parameter for texture coordinate t. The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter). |


## Filtering parameters

| attribute | values                                                                                                    | default              | description |
|-----------|-----------------------------------------------------------------------------------------------------------|----------------------|-------------|
| filterMin | nearest,linear,nearest-mipmap-nearest, linear-mipmap-nearest, nearest-mipmap-linear, linear-mipmap-linear | linear-mipmap-linear |  Texture minifying function that is used whenever the pixel being textured maps to an area greater than one texture element. The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter)           |
| filterMag | nearest,linear,nearest-mipmap-nearest, linear-mipmap-nearest, nearest-mipmap-linear, linear-mipmap-linear | linear               |  Texture magnification function is used when the pixel being textured maps to an area less than or equal to one texture element . The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter)          |

## Generation of Mipmaps