# Textures

The `<texture>` tag specifies a texture in the XML3D scene. It may be used in `<shader>` elements, `<data>` elements and `<mesh>` elements. The  `<texture>` itself specifies the name, the wrapping parameters and the filtering parameters of the texture. 

## Pixel Source
The texture's pixel source is given by its children. Currently supported children are the HTML elements `<img>` and `<video>`.

## Wrapping parameters
| attribute | values        | default | description                                      |
|-----------|---------------|---------|--------------------------------------------------|
| wrapS     | clamp, repeat | clamp   | Sets the wrap parameter for texture coordinate s. The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter).|
| wrapT     | clamp, repeat | clamp   | Sets the wrap parameter for texture coordinate t. The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter). |


## Filtering parameters

| attribute | values                                                                                                    | default              | description |
|-----------|-----------------------------------------------------------------------------------------------------------|----------------------|-------------|
| filterMin | nearest,linear,nearest-mipmap-nearest, linear-mipmap-nearest, nearest-mipmap-linear, linear-mipmap-linear | linear-mipmap-linear |  Texture minifying function that is used whenever the pixel being textured maps to an area greater than one texture element. The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter)           |
| filterMag | nearest,linear | linear |  Texture magnification function is used when the pixel being textured maps to an area less than or equal to one texture element . The values correspond to those available in [OpenGL](http://docs.gl/es2/glTexParameter)          |

## Power of Two Textures
In WebGL a power of two (POT) texture is one where both dimensions (x and y) are a power of two (eg. 256x512 or 64x64). Any other texture is considered non-power of two (NPOT).

This distinction is important because in WebGL NPOT textures may only be used with "clamp" wrapping and "linear" filtering, while POT textures support all wrapping and filtering modes. For this reason XML3D will internally scale any NPOT texture to a POT texture if any of the filtering or wrapping parameters are set to an invalid value.

## Generation of Mipmaps
Mipmaps are generated automatically if any of the set filter parameters require them.
In case of an NPOT texture it will first be scaled appropriately.

