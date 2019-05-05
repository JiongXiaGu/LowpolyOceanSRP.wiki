### Configuration environment
* The [color space](https://docs.unity3d.com/Manual/LinearLighting.html) for all examples is work at "Linear", you can also set the same color space, for better result.

* The [script running version](https://docs.unity3d.com/Manual/dotnetProfileSupport.html) is .Net4.0 .

* Configure LWRP. open "Depth Texture" and "Opaque Texture".

### Create simple water
* Create a plane, add the component "OceanRenderer", add the material and change the shader to "LowpolyOceanSRP/LowpolyOcean".
* Adjustment material or mesh parameters, when configuring, you can use the context menu of "OceanRenderer" and select "UpdateByRenderer" to update components.

### Create underwater effect
* Use "Assets/Create/LowpolyOceanSRP/UnderOceanData" to create underwater effect data.
* Create an empty gameObject and add component "UnderEffectVolume", add the underwater effect data just created.
* Create an empty object, add components "MeshFilter", "MeshRenderer", add mesh(this mesh you can find in package "LowpolyOcean/Models/Mark.fbx"), add material and change the shader to "LowpolyOceanSRP/UnderOceanMark", specify the underwater area.

### Build
* [ShaderVariants](https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html) need to be configured before Compilation. Can be configured by this shortcut method "Assets/LowpolyOceanSRP/UpdateShaderVariant", select the water material and underwater effect data that need to be compiled, and then execute this method.