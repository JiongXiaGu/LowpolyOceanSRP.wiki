Before you build game, you need to do some preparatory work.

## Configurate shader variants
In order to achieve underwater effect shader variants and some built-in shader references, configuration is required. [Shader Variant Collection](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html).

***

1.First create the shader variant collection and configure it.

There are two ways to choose between them.
### Using the methods provided by package

[[/Images/SaveShaderVariant2.PNG]]

Select the shader variant collection and underwater effect data, and then use this method to automatically configure the used shader variants.

### Using the methods provided by Unity

[[/Images/SaveShaderVariant.PNG]]

This method can obtain all the shadervariations.

***

2.Then configure the shader variant collection to "Graphics->Shader Preloading".

[[/Images/SaveShaderVariant3.PNG]]

***

3.Now you can build the game properly.