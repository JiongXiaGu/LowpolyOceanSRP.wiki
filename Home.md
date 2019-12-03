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
- The Graphics API needs to be higher than or equal to  [**DX11**](https://docs.unity3d.com/Manual/UsingDX11GL3Features.html) or [**OpenGL 4.1**](https://docs.unity3d.com/Manual/OpenGLCoreDetails.html) or **OpenGLES 3.2**, support **Tessellation shaders** and **Geometry shader**.
- Not supported [**Metal**](https://docs.unity3d.com/Manual/Metal.html).
- The runtime environment can be check with [this script](https://github.com/JiongXiaGu/LowpolyOceanSRP/blob/master/SystemEnvironment.cs)

## Q&A

* Can I use it in the built-in RP?

   No, but you can use the built-in pipeline version.

* How is the performance?

    The performance on the PC is good, and some functions may not be applicable on the mobile (for example, FFT waves).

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