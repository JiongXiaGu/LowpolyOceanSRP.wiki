_Low poly water SRP_ is a highly customizable water shader system, style is _Low poly_.

Supports water surface and under water effects, and under water effects can be seamlessly switches.

You can buy the LWRP version in [Unity asset store](https://assetstore.unity.com/packages/slug/134311) or use the [Built-in RP version](https://github.com/JiongXiaGu/LowpolyOcean) for free.

## Demo
- [GoogleDrive](https://drive.google.com/drive/folders/1velKf2LdrW4I9dhpaCaa2XS_lD5siBMy)
- [BaiduDisk](https://pan.baidu.com/s/1i-1KVi470Ro2tEPD6TGuEQ)

## Benefits and Features
- Low polygon style.
- Highly customizable.
- Vertex displacement wave.
- Support underwater effects.
- Most calculations run on the GPU.
- Two lighting styles (pixel and vertice).
- Compatible with _Lightweight RP_ and _PostProcessing v2_.

## Runtime environment
- Only support **perspective** camera
- Only support **Lightweight RP.Forward** rendering path.
- Script running version is **.Net4.0**.
- Most features are too expensive for mobile devices, so **not recommend for mobile devices**.
- The Graphics API needs to be higher than or equal to  [**DX11**](https://docs.unity3d.com/Manual/UsingDX11GL3Features.html) or [**OpenGL 4.3**](https://docs.unity3d.com/Manual/OpenGLCoreDetails.html), support **Tessellation shaders** and **Geometry shader**.
- Not supported [**Metal**](https://docs.unity3d.com/Manual/Metal.html).
- Currently supported to **Unity 2019.1.x**, **Lightweight RP 5.7.2**, **Core RP 5.7.2**.
- The runtime environment can be check with [this script](https://github.com/JiongXiaGu/LowpolyOceanSRP/blob/master/SystemEnvironment.cs)

## Q&A

* Has the project been completed? Will it be updated and supported in the future?

    Most of the functions have been completed, but many new functions will be added over time, such as delayed lighting will be added in the later updates, so this is a long-term update project.

* I don't know much about C# or shader. Can I use it?

    It's not a big problem. I've written many functions into components. If you know Unity Engine, it shouldn't be difficult. If you learn examples, I think you can add the water to your own scene.

* Can I use it in the built-in RP?

   No, but you can use the built-in pipeline version.

* How is the performance?

   It is not suitable for mobile devices and has good performance on PC.

* Why is your English so weird?

   Because my English is not good, many sentences are translated by software, including this one.

* I have more questions or suggestions.

    You can send to jiongxiagu@outlook.com and I will reply as soon as possible.

## Thanks

Unity Document : https://docs.unity3d.com/Manual/index.html

GPU Gems : https://developer.nvidia.com/gpugems/GPUGems/gpugems_pref01.html

Catlike Coding : https://catlikecoding.com/

Assassin’s Creed III: The tech behind (or beneath) the action : https://www.fxguide.com/featured/assassins-creed-iii-the-tech-behind-or-beneath-the-action/

Reference for HLSL : https://docs.microsoft.com/zh-cn/windows/desktop/direct3dhlsl/dx-graphics-hlsl

Assassin’s Creed: Black Flag – Waterplane : https://simonschreibt.de/gat/black-flag-waterplane/