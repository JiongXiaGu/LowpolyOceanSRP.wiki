# 环境

* 确定 [色彩空间(Color space)](https://docs.unity3d.com/Manual/LinearLighting.html) 为 **线性(Linear)**,可以确保更好的显示效果.
* 确定 [脚本运行版本(Script running version)](https://docs.unity3d.com/Manual/dotnetProfileSupport.html) 大于或等于 **.Net4.0**.
* 确定配置好了轻型渲染管道(LWRP),并开启了 "Depth Texture" 和 "Opaque Texture"选项.


# 场景


# 构建
在构建之前,还需要配置一些东西,具体查看下面的说明.

## 配置着色器变体
因为完全编译所有支持水底效果的着色器变体需要很多时间, 所以所有的水底效果着色器关键词都写成 "[shader_feature](https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html)" 类型, 针对场景配置 [着色器变体合集](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html) 在编译时能节省非常多的时间, 实现细节可以参考 [这里](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html) .