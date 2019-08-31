# Environment
* The [color space](https://docs.unity3d.com/Manual/LinearLighting.html) for all examples is work at "Linear", you can also set the same color space, for better result.

* The [script running version](https://docs.unity3d.com/Manual/dotnetProfileSupport.html) is .Net4.0 .

* Configure LWRP. open "Depth Texture" and "Opaque Texture".

# Scene


# Build
Before you build game, you need to do some preparatory work.

## Configurate shader variants
Because it takes a lot of time to fully compile all shader variants that support underwater effects, all underwater effect shader keywords are written as "[shader_feature](https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html) "Type, for scene configuration [shader variant collection](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html) can save a lot of time at compile time, implementation details can refer to [here](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html).