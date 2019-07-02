层次系统,自由的定义和控制海浪,涟漪和泡沫效果.

![1](https://github.com/JiongXiaGu/LowpolyOceanSRP/wiki/Level-system-cn/Images/OceanLevelComponent.PNG)
!(1)[https://github.com/JiongXiaGu/LowpolyOceanSRP/wiki/Level-system-cn/Images/OceanLevelComponent.PNG]

## 浪 (Wave)
当前内置了两种浪模式,具体区别可见下表:

| 功能 | Gerstner Wave | FFT |
| :--: | :--: | :--: |
| 平铺 | 根据世界坐标生成 | 镜像平铺到世界 |
| 多样性 | 单调 | 绚丽 |
| 浮力 | CPU直接计算偏移 | 偏移贴图拷贝到CPU内存 |
| 性能 | 10 分 | 8 分 |
| [材质选项](Water-cn) | 仅支持"Enable"选项 | 仅支持"Mirror"选项 |

### Gerstner Wave
适合制作可以无限航行的海面,使用多个波叠加而成.

可以通过 "Assets/LowpolyOceanSRP/LevelEffects/Wave Gerstner" 进行创建配置文件.

### FFT Wave
可以做无限的海面,因为是镜像平铺,所以在平铺接缝处会有瑕疵,适合做固定场景的无限海面.

可以通过 "Assets/LowpolyOceanSRP/LevelEffects/Wave FFT" 进行创建配置文件.

### Custom Wave
如果对浪有特殊要求,你可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.WaveEffectBase",创建自己的浪效果.

## 涟漪 (Ripple)
当前内置了一种涟漪模式.

### Planar Ripple
一种使用2D的方式计算涟漪.

可以通过 "Assets/LowpolyOceanSRP/LevelEffects/Ripple Planar" 进行创建配置文件.

### Custom Ripple
如果对涟漪有特殊要求,你可以通过继承类 "JiongXiaGu.LowpolyOceanSRP.Level.RippleEffectBase",创建自己的涟漪效果.

## 泡沫 (Foam)

