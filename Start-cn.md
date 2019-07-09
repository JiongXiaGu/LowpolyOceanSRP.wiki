# 环境

* 确定 [色彩空间(Color space)](https://docs.unity3d.com/Manual/LinearLighting.html) 为 **线性(Linear)**,可以确保更好的显示效果.
* 确定 [脚本运行版本(Script running version)](https://docs.unity3d.com/Manual/dotnetProfileSupport.html) 大于或等于 **.Net4.0**.
* 确定配置好了轻型渲染管道(LWRP),并开启了 "Depth Texture" 和 "Opaque Texture"选项.


# 场景


# 构建
在构建之前,还需要配置一些东西,具体查看下面的说明.

## 配置着色器变体
为了实现水底效果和一些内置着色器引用,需要配置 [着色器变体合集](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html).

***

1.首先创建着色器变体合集,并且配置它.

这里有两种方法可以使用,可以在这两个选择一个.
### 使用提供的快捷方法

[[/Images/SaveShaderVariant2.PNG]]

选择需要输出的着色器变体合集 和 水体效果数据,使用这个方法可以自动配置需要的着色器变体.

### 使用Unity自带的方法

[[/Images/SaveShaderVariant.PNG]]

或者使用Unity自带的方法获取到所有着色器变体.

***

2.然后再把着色器变体合集配置到 Graphics->Shader Preloading.

[[/Images/SaveShaderVariant3.PNG]]

***

3.然后可以正常的构建游戏了.
