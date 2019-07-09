层次系统,自由的定义和控制海浪,涟漪和泡沫效果.

## Component
主要控制组件为 "OceanLevel", 可以通过赋值效果配置实现不同的效果,运行时或编辑器模式下都行. 

参数描述见下图:

[[/Images/OceanLevelComponent.PNG|OceanLevelComponent]]

| 参数名 | 描述 |
| :-- | :-- |
| RangeGeneraterShader | 计算层次范围的着色器,使用默认值就好. |
| **TextureSize** | 主要的贴图大小. |
| - _LevelTextureSize_ | 层次贴图大小,决定不同层次使用的贴图. |
| - _WaveTextureSize_ | 浪贴图大小. |
| - _RippleTextureSize_ | 涟漪贴图大小. |
| - _FoamTextureSize_ | 泡沫贴图大小. |
| Radius | 层的半径,决定计算的区域大小, Transform组件的比例(Scale)会影响真实的半径. |
| Wave | [浪效果配置](#Wave). |
| Ripple | [涟漪效果配置](#Ripple) |
| Foam | [泡沫效果配置](#Foam) |
| WaveFoam | 根据浪生成的泡沫效果配置. |
| RippleFoam | 根据涟漪生成的泡沫效果配置. |
| **Definitions** | 细节定义,排序方式应该根据 _Scale_ 从小到大.在调节时,场景窗口会简单的显示范围. |
| - _Scale_ | 区域比例,范围在0~1,指定这个层次的大小比例. |
| - _Contents_ | 计算的内容.你可以在不同的层次决定计算不同的内容,比如说靠后的层次可能就不需要计算涟漪,那样可以节省性能. |

## Wave
浪,当前提供了两种浪效果,具体区别可见下表:

| 功能 | Gerstner Wave | FFT |
| :--: | :--: | :--: |
| 平铺 | 根据世界坐标生成 | 镜像平铺到世界 |
| 多样性 | 单调 | 绚丽 |
| 浮力 | CPU直接计算偏移 | 偏移贴图拷贝到CPU内存 |
| 性能 | 10 分 | 8 分 |
| 材质选项 | 仅支持"Enable"选项 | 仅支持"Mirror"选项 |

在使用时应该注意材质的配置,浪有两种平铺模式,分别是 根据世界坐标生成 和 镜像平铺到世界,不同的平铺模式使用的关键词不同,可以依照上表进行检查.

[[/Images/WaveShaderOptions.PNG]]

### Gerstner Wave
算法参考的是 [这里](https://developer.nvidia.com/gpugems/GPUGems/gpugems_ch01.html).

可以通过 "Assets/LowpolyOceanSRP/LevelEffects/Wave Gerstner" 进行创建配置文件.

[[/Images/WaveGerstnerOptions.PNG]]

| 参数名 | 描述 |
| :-- | :-- |
| **Shaders** | 计算着色器,使用默认值就好. |
| **Quality** |  |
| UseHalfPrecision | 是否使用一半的精度? |
| IsLimitUpdate | 是否限制更新频率? |
| UpdateInterval | 更新间隔时间,单位为秒. |
| **Wave** |  |
| **Parts** | 叠加的波. |
| - _Amplitude_ | 振幅. |
| - _Steepness_ | 倾斜度. |
| - _Length_ | 长度. |
| - _Speed_ | 速度. |
| - _Angle_ | 角度. |

### FFT Wave
可以做无限的海面,因为是镜像平铺,所以在平铺接缝处会有瑕疵.

可以通过 "Assets/LowpolyOceanSRP/LevelEffects/Wave FFT" 进行创建配置文件.

[[/Images/WaveFFTOptions.PNG]]

| 参数名 | 描述 |
| :-- | :-- |
| **Shaders** | 计算着色器,使用默认值就好. |
| **Quality** |  |
| IsRunningInSceneView | 是否在预览窗口运行? |
| UseHalfPrecision | 是否使用一半的精度进行计算? |
| Size | 计算的区域大小. |
| IsLimitUpdate | 是否限制更新频率? |
| UpdateInterval | 更新间隔时间,单位为秒. |
| IsCopyToCPU | 是否将结果拷贝到CPU,如果关闭则计算不了浮力了. |
| CopyInterval | 拷贝到CPU的间隔时间. |
| **Wave** |  |
| Seed | 种子. |
| TileSize | 平铺到世界的大小. |
| TimeScale | 时间缩放. |
| Amplitude | 浪的振幅. |
| Lenght | 浪的长度. |
| Gravity | 重力. |
| Wind | 风的方向和大小. |
 
### Custom Wave
如果对浪有特殊要求,可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.WaveEffectBase",创建自己的效果.

## Ripple
涟漪,当前提供了一种涟漪模式.

### Planar Ripple
一种使用2D的方式计算涟漪.

位移量是通过拷贝GPU计算结果, 因为图片格式的问题,计算量会至少提高4倍,所以没有提供计算偏移量部分的代码.

可以通过 "Assets/LowpolyOceanSRP/LevelEffects/Ripple Planar" 进行创建配置文件.

[[/Images/RipplePlanarOptions.PNG|0]]

| 参数名 | 描述 |
| :-- | :-- |
| **Shaders** | 计算着色器,使用默认值就好. |
| **Quality** |  |
| UseHalfPrecision | 是否使用一半的精度? |
| **Ripple** |  |
| Stride | 采样步幅. |
| Attenuation | 衰减量. |
| Speed | 传播速度. |
| UpdateInterval | 更新间隔. |

### Custom Ripple
如果对涟漪有特殊要求,可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.RippleEffectBase",创建自己的效果.

## Foam
泡沫, 泡沫生成分为 浪产生的泡沫, 涟漪产生的泡沫, 指定区域生成泡沫.

不过当前只提供了指定区域生成泡沫的方法, 因为我发现当前艺术风格不需要很多泡沫效果就可以很漂亮,不过我会尝试使用粒子完善泡沫效果.

### Custom Foam
提供了一些泡沫效果的接口,如果有需要可以很容易的拓展泡沫效果.

如果对泡沫区域有特殊要求,可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.FoamEffectBase",创建自己的效果.

如果对浪生成的泡沫有特殊要求,可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.WaveFoamEffectBase",创建自己的效果.

如果对涟漪生成的泡沫有特殊要求,可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.RippleFoamEffectBase",创建自己的效果.

