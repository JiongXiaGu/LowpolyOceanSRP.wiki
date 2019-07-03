在构建之前,还需要配置一些东西,具体查看下面的说明.

## 着色器变体
为了实现水底效果着色器变体和一些内置着色器引用,需要配置 [着色器变体合集](https://docs.unity3d.com/Manual/OptimizingShaderLoadTime.html).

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

2.然后再把着色器变体合集配置到 Graphics->Shader Preloading 内.

[[/Images/SaveShaderVariant3.PNG]]

***

3.然后可以构建项目了.
