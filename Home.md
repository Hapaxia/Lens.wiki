Welcome to Lens!  
by [Hapaxia](http://github.com/Hapaxia)

## Shaders List
- [Basic](#basic-shaders)
  - [default.frag](#default)
  - [ignoreColor.frag](#ignoreColor)
  - [standard.frag](#standard)
  - [blend.frag](#blend)
  - [blendColor.frag](#blendColor)
- [Special](#special-shaders)
  - [scanline.frag](#scanline)
  - [adjustments.frag](#adjustments)
  - [multiGradient.frag](#multiGradient)

## Introduction
Lens is a collection of basic OpenGL shaders, mainly for use with [SFML]'s graphics module.

The GLSL version is kept low so that they are compatible with [SFML]'s graphics module but can be used with OpenGL without [SFML].

With that said, all examples here will be shown with [SFML].

The only type of shader current available here is the fragment shader.

Each fragment shader has its own requirement for uniforms. Some may require a number of pieces of information and some may require none at all.

The shaders can be used as-is - loaded as fragment shaders and applied when drawn to a render target.  
However, they can also be used as a learning step or a starting point for other shaders.

The shader "default.frag" is effectively identical to the default shader used by SFML. e.g. it does what it would do if no shader was provided.  
However, this can be combined with other shaders to make a single shader when the fragment shader does not need to change or can be a starting point for others.

> The "default" fragment shader is what SFML does _when there is a texture_ so the texture uniform must be set. If there is no texture, either don't use this shader or modify it to skip the texture.

## Shaders
> The `color` is the provided color to the shader. This is "gl_Color" and is provided by SFML using vertex colors (remember that these are interpolated).

> The list provided at the top of each shader is the list of uniforms available in the shader.

### Basic Shaders
#### `default`
- `texture`  
  defines the texture to be used

A fragment shader that takes a `texture` and multiplies it with the given `color`.

#### `ignoreColor`
- `texture`  
  defines the texture to be used

A fragment shader that takes a `texture` but does not multiply it with the given `color`.

#### `standard`
- `texture`  
  defines the texture to be used
- `amount` (0-1) default: 1  
  defines the amount of the color to use

A fragment shader that takes a `texture` and multiplies it with the given `color`.  
This is interpolated linearly from the texture without the color to the texture multiplied with the color using `amount` as the ratio of this interpolation.  
0 is the texture only (color is ignored) and 1 is the texture fully multiplied with the color (same as "default").

#### `blend`
- `texture`  
  defines the texture to be used
- `amount` (0-1) default: 0  
  defines the amount of the color to use

A fragment shader that takes a `texture` and blends it with the given `color`.  
This is interpolated linearly from the texture only to the plain color using `amount` as the ratio of this interpolation.  
0 is the texture only (color is ignored) and 1 is the color only (texture is ignored).
> This is not color multiplication. This is actual blending so can be used for "tints" etc. with the strength controlled with the amount.

#### `blendColor`
- `texture`  
  defines the texture to be used
- `amount` (0-1) default: 0  
  defines the amount of the color to use

A fragment shader that takes a `texture` and blends it with the given `color`.  
This is interpolated linearly from the texture only to the plain color using `amount` as the ratio of this interpolation.  
0 is the texture only (color is ignored) and 1 is the color only (texture is ignored).  
The alpha of the texture is completely ignored; the alpha of the color is used.
> This is not color multiplication. This is actual blending so can be used for "tints" etc. with the strength controlled with the amount.  
> This differs from "blend" is that this shader uses the color's alpha whereas **blend** interpolates the alpha as well as the color. This shader provides the ability to avoid interpolating that alpha.

### Special Shaders
#### `scanline`
- `texture`  
  defines the texture to be used
- `amount` (0-1) default: 1  
  defines the amount of the color to use
- `thickness` (1+) default: 1   
  defines the thickness of the lines
- `spacing` (1+) default: 1  
  defines the spacing between each line

A fragment shader that takes a `texture` and multiplies it with the given `color` (as usual).  
Added to this is a "scanline" effect that darkens some horizontal lines.  
The amount represents how much the texture is darkened on the scanlines (0 is no effect, 1 is fully black).  
The thickness is how thick each scanline is whereas the spacing is the size of the gap between each scanline (effectively the thickness of the non-scanline parts).  
> The alpha from the color-multiplied texture is used; this isn't affected by the darkening.

#### `adjustments`
- `texture`  
  defines the texture to be used
- `useTexture`  
  a boolean specifying whether a texture should be used
- `gamma` (>0) default: 1  
  defines the gamma adjustment
- `desaturaion` (0-1) default: 0  
  defines the thickness of the lines
- `inversion` (0-1) default: 0  
  defines the spacing between each line
- `contrast` (-1 - 1) default: 0  
  defines the spacing between each line
- `brightness` (-1 - 1) default: 0  
  defines the spacing between each line

A fragment shader that takes a `texture` and applies post-processing color adjustments.  
If useTexture is true, the texture is used otherwise the color is used only, allowing non-textured objects to be used as well.

If useTexture is true, the following adjustments are applied, in order:
- gamma
- desaturation
- inversion
- multiply with color
- contrast
- brightness
> The alpha is the texture's alpha multiplied with the color's alpha

If useTexture is false, the following adjustments are applied, in order:
- gamma
- desaturaion
- inversion
- contrast
- brightness
> The alpha is the color's alpha

The gamma is logarithmic. If gamma is 1, there is no change. Lower values lower the gamma; Higher values raise the gamma.
> 0 is not allowed; this would cause division by zero.

The desaturation removes color by converting to a grey and and scaling this conversion by the desaturation value: 0 is no desaturation, 1 is full desaturation/greyscale.  
> This is not just an "average" greyscale conversion; this uses properly weighted colors components to convert more accurately to grey.

The inversion amount simply inverts the color by inverting each of the color's components: red, green and blue. e.g. white is the inversion of black, red is the inversion of cyan and blue is the inversion of yellow. 0 is no inversion, 1 is completely inverted. A value of exactly 0.5 will result in a mid grey.

Both contrast and brightness increases the amount if above zero and decreases amount if below zero. Often, the most useable values will be around (-0.5 - 0.5).

#### `multiGradient`
- `useTexture`  
  a boolean specifying whether a texture should be used
- `numberOfSteps`  
  an integer specifying the number of steps of the gradient are provided
- `windowHeight`  
  an integer specifying the height of the window (or other render target)
- `texture`  
  defines the texture to be used
- `heights`  
  an array of floats specifying the height of each step (provided color)
- `colors`  
  an array of colors to use at each step (each given height)

A fragment shader that applies a gradient with multiple steps by multiplying the color with the current color (either the color-multiplied texture or just the color).  
> The window (or other render target) height _must_ be provided!

If useTexture is true, the texture is used otherwise the color is used only, allowing non-textured objects to be used as well.
The numberOfSteps is the number of steps provided in the gradient. This should match the number of heights and the number of colors provided.  
> The number of heights and the number of colors must be equal or greater; it's not required to be exactly equal.  
To set the uniform for heights and colors in SFML, you'll need to use `setUniformArray`.







## Note
> IMPORTANT: to use the shaders with text, the texture must not be disabled.

Lens is published under the zlib [licence][Licence].  
Lens is designed for use with [SFML] version 3 but will likely be compatible with older versions.











[SFML]: https://sfml-dev.org
[Licence]: https://github.com/Hapaxia/Lens/blob/master/license.txt
