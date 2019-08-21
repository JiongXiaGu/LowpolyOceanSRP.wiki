# 环境

* 确定 [色彩空间(Color space)](https://docs.unity3d.com/Manual/LinearLighting.html) 为 **线性(Linear)**,可以确保更好的显示效果.
* 确定 [脚本运行版本(Script running version)](https://docs.unity3d.com/Manual/dotnetProfileSupport.html) 大于或等于 **.Net4.0**.
* 确定配置好了轻型渲染管道(LWRP),并开启了 "Depth Texture" 和 "Opaque Texture"选项.


# 场景


# 构建
在构建之前,还需要配置一些东西,具体查看下面的说明.

## 配置着色器变体
为了实现水底效果和一些内置着色器引用,需要配置 [着色器变体合集](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html).

实现细节可以参考 [这里](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html) .