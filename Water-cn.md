水面分为两个部分,显示效果(折射,反射)和位移效果(海浪,涟漪).显示效果是由水体材质控制,位移可以由材质控制,或者使用[自定义海浪系统](Custom-wave-cn).

## 支持的功能

### 顶点位移
| 名称 | 描述 |
| -- | -- |
| **Tessellation** | 曲面细分,仅支持DX11. |
| - _Fixed_ | 固定细分值. |
| - _Distance_ | 按摄像机距离确定细分值. |
| **Horizontal Offset** | 顶点横向偏移. |
| - _Blend1_ | 使用一个参数进行偏移. |
| **Wave Gerstner** | _Gerstner Wave_ 模式. |
| - _Blend4_ | 使用4个参数生成. |
| - _Blend6_ | 使用6个参数生成. |
| - _Blend8_ | 使用8个参数生成. |
| - _Blend12_ | 使用12个参数生成. |
| **Level Wave** | [OceanLevel系统](Level-system-cn)生成的浪贴图. |
| - _Enable_ | 使用多层浪贴图,如 _Gerstner Wave Effect_ 启用该选项. |
| - _Mirror_ | 使用一张贴图进行镜像平铺,如 _FFT Wave Effect_ 启用该选项. |
| **Level Ripple** | [OceanLevel系统](Level-system-cn)生成的涟漪贴图. |
| - _Enable_ | 使用多层涟漪贴图,如 _Planar Ripple Effect_ 启用该选项. |

### 水体正面
| 名称 | 描述 |
| -- | -- |
| **Main Light** | 主灯光光照模型. |
| - _Blinn-Phong_ | Blinn-Phong 光照模型. |
| - _SunShine_ | 一种模拟太阳光的光照. |
| **Main Light Style** | 主灯光光照风格. |
| - _Pixel_ | 根据像素进行光照计算. |
| - _Flat_ | 根据三角网格进行光照计算. |
| **Point Light** | 点光灯/聚光灯光照模型. |
| - _Blinn-Phong_ | Blinn-Phong 光照模型. |
| **Point Light Style** | 点光灯/聚光灯光照风格. |
| - _Pixel_ | 根据像素进行光照计算. |
| - _Flat_ | 根据三角网格进行光照计算. |
| **Refraction** | 折射效果. |
| - _Simple_ | 透明效果,不对折射内容进行任何操作. |
| - _Offst_ | 进行偏移的折射效果,在简单的场景内效果较好,可能不会出现折射偏移错误的效果. |
| - _OffsetSample_ | 进行偏移的折射效果,但是对折射内容进行采样,确保折射相对正确,可能会对性能有影响. |
| **Refraction Clarity** | 折射清晰度计算方法. |
| - _Linear_ | 线性. |
| - _Exponential_ | 指数. |
| - _ExponentialSquared_ | 指数平方. |
| **Reflection** | 反射效果. |
| - _Color_ | 直接返回指定颜色. |
| - _CubeTexture_ | 使用立方体纹理. |
| - _Probes_ | 使用探针. |

### 水体背面
| 名称 | 描述 |
| -- | -- |
| **Back Side Main Light** | 背面主灯光光照模型. |
| - _Blinn-Phong_ | 类似 Blinn-Phong 的光照模型. |
| **Back Side Main Light Style** | 背面主灯光光照风格. |
| - _Pixel_ | 根据像素进行光照计算. |
| - _Flat_ | 根据三角网格进行光照计算. |
| **Back Point Light** | 背面点光灯/聚光灯光照模型. |
| - _Blinn-Phong_ | 类似 Blinn-Phong 的光照模型. |
| **Back Point Light Style** | 背面点光灯/聚光灯光照风格. |
| - _Pixel_ | 根据像素进行光照计算. |
| - _Flat_ | 根据三角网格进行光照计算. |
| **Back Side Refraction** | 背面折射效果. |
| - _Simple_ | 透明效果,不对折射内容进行任何操作. |
| - _Offst_ | 进行偏移的折射效果. |

### 特殊的
| 名称 | 描述 |
| -- | -- |
| **FoamStyle** | 泡沫显示风格. |
| - _Color_ | 指定颜色. |
| - _BlendTexture1x2_ | 使用一张贴图,指定打洞的区域,使用两个位移参数进行混合. |
| **Foam** | 泡沫生成方式. |
| - _WaveHeight_ | 根据海浪高度生成. |
| - _LevelSystem_ | 使用[OceanLevel系统](Level-system-cn)生成的泡沫贴图. |
| **FoamEyeDepthMode** | 边缘泡沫生成模式. |
| - _Simple_ | 根据眼镜观察的水体深度进行泡沫生成. |
| **FoamSphere** | 泡沫球,一种简单的可以指定钓鱼区域的泡沫. |
| - _Count1_ | 支持一个泡沫球. |
| - _Count2_ | 支持两个泡沫球. |
| **AreaClip** | 水体裁剪,指定不显示水体的区域. |
| - _Simple_ | 一种仅支持不透明物体的裁剪. |
