Level system, free to define and control the effects of waves, ripples and foam.

## Component
The main control component is "OceanLevel", which can be used to implement different effects through the assignment effect configuration, either in player mode or in editor mode.

Parameter Description:

[[/Images/OceanLevelComponent.PNG|OceanLevelComponent]]

| Name | Description |
| :-- | :-- |
| RangeGeneraterShader | Calculate shader, just use the default value. |
| **TextureSize** |  |
| - _LevelTextureSize_ | Range texture size. |
| - _WaveTextureSize_ | Wave texture size. |
| - _RippleTextureSize_ | Ripple texture size. |
| - _FoamTextureSize_ | Foam texture size. |
| Radius | The radius determines the size of the calculated area. The scale of the Transform component affects the real radius. |
| Wave | [Wave effect configuration](#Wave). |
| Ripple | [Ripple effect configuration](#Ripple) |
| Foam | [Foam effect configuration](#Foam) |
| WaveFoam | Wave foam effect configuration. |
| RippleFoam | Ripple foam effect configuration. |
| **Definitions** | The definition of the details, the sorting method should be based on _Scale_ from small to large. When adjusting, the scene window will simply display the range. |
| - _Scale_ | The ratio of the area, ranging from 0 to 1, specifies the size ratio of this level. |
| - _Contents_ | Calculated content. You can decide to calculate different content at different levels. For example, the lower level may not need to calculate ripple, which can save performance. |

## Wave
Wave,Two wave effects are currently available, the specific differences can be seen in the following table:

| Function | Gerstner Wave | FFT |
| :--: | :--: | :--: |
| Tile | Generated from world coordinates | Mirror tiled to the world |
| Buoyancy | CPU directly calculates the offset | Offset texture copy from GPU to CPU |
| Performance | 10 | 8 |
| Material options | Only "Enable" option is supported | Only the "Mirror" option is supported |

When using it, you should pay attention to the configuration of the material. Waves have two tile modes, which are generated from world coordinates and mirror tiled to the world. The different tile modes use different keywords, which can be checked according to the above table.

[[/Images/WaveShaderOptions.PNG]]

### Gerstner Wave
Use the algorithm provided by [here](https://developer.nvidia.com/gpugems/GPUGems/gpugems_ch01.html).

Configuration file can be created via "Assets/LowpolyOceanSRP/LevelEffects/Wave Gerstner".

[[/Images/WaveGerstnerOptions.PNG]]

| Name | Description |
| :-- | :-- |
| **Shaders** | Calculate shader, just use the default value. |
| **Quality** |  |
| UseHalfPrecision | Is it calculated using half the precision? |
| IsLimitUpdate | Limit the frequency of updates? |
| UpdateInterval | The update interval, the unit is seconds. |
| **Wave** |  |
| **Parts** |  |
| - _Amplitude_ | Amplitude. |
| - _Steepness_ | Steepness. |
| - _Length_ | Length. |
| - _Speed_ | Speed. |
| - _Angle_ | Euler angle. |

### FFT Wave
You can make unlimited sea surface, because it is mirror tiled, so there will be flaws in the tiled joints.

Configuration file can be created via "Assets/LowpolyOceanSRP/LevelEffects/Wave FFT".

[[/Images/WaveFFTOptions.PNG]]

| Name | Description |
| :-- | :-- |
| **Shaders** | Calculate shader, just use the default value. |
| **Quality** |  |
| IsRunningInSceneView | Is it running in the preview window? |
| UseHalfPrecision | Is it calculated using half the precision? |
| Size | Calculated area size. |
| IsLimitUpdate | Limit the frequency of updates? |
| UpdateInterval | The update interval, the unit is seconds. |
| IsCopyToCPU | Whether to copy the result to the CPU, if it is closed, the buoyancy can not be calculated. |
| CopyInterval | The interval to copy to the CPU, the unit is seconds. |
| **Wave** |  |
| Seed | Seed. |
| TileSize | Tiled world size. |
| TimeScale | TimeScale. |
| Amplitude | Amplitude. |
| Lenght | Lenght. |
| Gravity | Gravity. |
| Wind | Direction and strength of the wind. |
 
### Custom Wave
If you have special requirements for waves, you can create your own effects by inheriting the class "JiongXiaGu.LowpolyOceanSRP.Level.WaveEffectBase".

## Ripple
Ripple, there is currently a mode available.

### Planar Ripple
A way to calculate ripple using 2D.

The amount of displacement is calculate on the GPU. Because of the image format problem, the amount of calculation will increase by at least 4 times, so there is no code that provides the CPU to calculate the displacement.

Configuration file can be created via "Assets/LowpolyOceanSRP/LevelEffects/Ripple Planar".

[[/Images/RipplePlanarOptions.PNG|0]]

| Name | Description |
| :-- | :-- |
| **Shaders** | Calculate shader, just use the default value. |
| **Quality** |  |
| UseHalfPrecision | Is it calculated using half the precision? |
| **Ripple** |  |
| Stride | Stride. |
| Attenuation | Attenuation. |
| Speed | The speed of diffusion. |
| UpdateInterval | The update interval, the unit is seconds. |

### Custom Ripple
If you have special requirements for ripple, you can create your own effects by inheriting the class "JiongXiaGu.LowpolyOceanSRP.Level.RippleEffectBase".

## Foam
Foam, foam is divided into foams produced by waves, foams produced by ripple, foams in designated areas.

However, currently only the method of generate foam in the specified area is provided, because I found that the current art style does not require a lot of foam effects can be very beautiful, but I will try to use the particles to perfect the bubble effect.

### Custom Foam
Provides some foam effect interface, which can easily expand the foam effect if needed.

If you have special requirements for the foam area, you can create your own effect by inheriting the class "JiongXiaGu.LowpolyOceanSRP.Level.FoamEffectBase".

If you have special requirements for the foam generate by the wave, you can create your own effect by inheriting the class "JiongXiaGu.LowpolyOceanSRP.Level.WaveFoamEffectBase".

If you have special requirements for the foam generate by the ripple, you can create your own effect by inheriting the class "JiongXiaGu.LowpolyOceanSRP.Level.RippleFoamEffectBase".