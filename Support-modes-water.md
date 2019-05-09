
### Vertex
| Type name | Support modes |
| -- | -- |
| **Tessellation** | Mesh subdivision, Only work in DX11. |
| - _Fixed_ | Fixed subdivision value. |
| - _Distance_ | Determine the subdivision value by distance. |
| **Horizontal Offset** | Vertex position dynamic offset. |
| - _Blend1_ | Use one method to calculate. |
| **Wave Gerstner** | Use _Gerstner_ to calculate the waves. |
| - _Blend4_ | Blend up to 4 waves. |
| - _Blend6_ | Blend up to 6 waves. |
| - _Blend8_ | Blend up to 8 waves. |

### Fron Side
| Type name | Support modes |
| -- | -- |
| **Main Light** | Main light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong. |
| - _SunShine_ | Simulate sunlight. |
| **Main Light Style** | Main light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **Point Light** | Point/Spot light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Point Light Style** | Point/Spot light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **Refraction** | refraction effect. |
| - _Simple_ | Direct display of refraction content without any action. |
| - _Offst_ | Offset the refraction content. |
| - _OffsetSample_ | Offset the refraction content and sample the refraction content to ensure that the wrong content is not displayed.(Expensive performance) |
| **Refraction Clarity** | Refraction clarity algorithm. |
| - _Linear_ | Linear depth. |
| - _Exponential_ | exp(factor) |
| - _ExponentialSquared_ | exp(factor * factor) |
| **Reflection** | Reflection effect. |
| - _Color_ | Return color only. |
| - _CubeTexture_ | Use cubetexture. |
| - _Probes_ | Use reflective probe. |

### Back Side
| Type name | Support modes |
| -- | -- |
| **Back Side Main Light** | water back side light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Back Side Main Light Style** | water back side main light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **Back Point Light** | water back side Point/Spot light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Back Point Light Style** | water back side Point/Spot light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **Back Side Refraction** | water back side refraction effect. |
| - _Simple_ | Direct display of refraction content without any action. |
| - _Offst_ | Offset the refraction content. |
| **AreaClip** | Water area clip method. |
| - _Simple_ | Only supports opaque objects. |

### Special
| Type name | Support modes |
| -- | -- |
| **FoamStyle** | Foam display style/type. |
| - _Color_ | Use only color. |
| - _BlendTexture1x2_ | Use a texture, two parameters. |
| **Foam** |  |
| - _WaveHeight_ | Generate foam base on the height of the waves. |
| **FoamEyeDepthMode** | Used on the coast. |
| - _Simple_ |  |
| **FoamSphere** | Can specify foam area, such as a fishing area. |
| - _Count1_ | Support up to one area. |
| - _Count2_ | Support up to two area. |
