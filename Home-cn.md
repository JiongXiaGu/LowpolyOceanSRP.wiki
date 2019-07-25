_Low poly water SRP_ 是一个可高度自定义的水体系统,为低多边形风格.

支持水体表面和水底效果,而且水底效果可以无缝切换.

你可以免费使用[内置管道版本](https://github.com/JiongXiaGu/LowpolyOcean),或者通过[Unity商城](https://assetstore.unity.com/packages/slug/134311)购买轻型管道版本.

## 演示
- [谷歌网盘](https://drive.google.com/drive/folders/1velKf2LdrW4I9dhpaCaa2XS_lD5siBMy)
- [百度网盘](https://pan.baidu.com/s/1i-1KVi470Ro2tEPD6TGuEQ)

## 优点和特点
- 低多边形风格.
- 高度可定制.
- 使用顶点偏移的浪.
- 支持无缝切换的海底模式.
- 大多数计算都通过GPU进行.
- 支持两种光照风格 (像素 和 三角网格).
- 兼容 _Lightweight RP_ and _PostProcessing v2_.

## 运行环境
- 仅支持 **透视(Perspective)** 相机
- 仅支持 **Lightweight RP.Forward** 渲染路径.
- 脚本运行在 **.Net4.0**.
- 大多数方法对于移动设备过于昂贵,所以**不推荐在移动设备上运行**.
- Graphics API 需要高于或等于 [**DX11**](https://docs.unity3d.com/Manual/UsingDX11GL3Features.html) 或 [**OpenGL 4.3**](https://docs.unity3d.com/Manual/OpenGLCoreDetails.html), 支持 **Tessellation shaders** 和 **Geometry shader**.
- 不支持 [**Metal**](https://docs.unity3d.com/Manual/Metal.html).
- 当前支持到 **Unity2019.1.x**, **Lightweight RP 5.7.2**, **Core RP 5.7.2**.
- 详细运行环境可以在任意项目中添加 [这脚本](https://github.com/JiongXiaGu/LowpolyOceanSRP/blob/master/SystemEnvironment.cs) 进行检测查询.

## 常见问题

* 这个项目已经完成了吗?以后会更新并且支持么?

    大多数功能已经完成了,但是会有很多的新功能会随着时间的推移加入,像延迟光照就会在后面的更新中加入,所以说这是一个长期更新的项目.

* 我没有 C# 或 着色器 基础,我能正常的使用么?

    问题不大,很多功能我都写成了组件,如果你了解Unity引擎,那么使用起来不难,如果你去了解示例场景,那我觉得你完全可以把水体添加到你自己的场景.

* 我可以在内置管道内使用它么?

   不能,因为两个管道相差比较多,而且内置管道将面临淘汰,所以将不会对内置管道进行适配,但是你可以使用已经开源的内置管道版本.个人推荐使用轻型管道版本,因为性能有很大的提升,功能也多于内置管道版.

* 性能怎么样?

   不适合移动设备,但是在PC设备上有良好的性能.

* 我还有更多问题或建议.

    你可以将内容发送到邮箱 jiongxiagu@outlook.com, 我会尽快进行答复.

## 感谢

Unity Document : https://docs.unity3d.com/Manual/index.html

GPU Gems : https://developer.nvidia.com/gpugems/GPUGems/gpugems_pref01.html

Catlike Coding : https://catlikecoding.com/

Assassin’s Creed III: The tech behind (or beneath) the action : https://www.fxguide.com/featured/assassins-creed-iii-the-tech-behind-or-beneath-the-action/

Reference for HLSL : https://docs.microsoft.com/zh-cn/windows/desktop/direct3dhlsl/dx-graphics-hlsl

Assassin’s Creed: Black Flag – Waterplane : https://simonschreibt.de/gat/black-flag-waterplane/
