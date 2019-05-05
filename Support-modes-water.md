
| Type name | Support modes |
| -- | -- |
| **Tessellation** | Mesh subdivision, Only work in DX11. |
| - _Fixed_ | Fixed subdivision value. |
| - _Distance_ | Determine the subdivision value by distance. |
| **Wave Gerstner** | Use _Gerstner_ to calculate the waves. |
| - _Blend4_ | Blend up to 4 waves. |
| - _Blend6_ | Blend up to 6 waves. |
| - _Blend8_ | Blend up to 8 waves. |
| **Main Light** | Main light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Main Light Style** | Main light lighting style. |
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
| **Reflection** | reflection effect. |
| - _Color_ | Return color only. |
| - _CubeTexture_ | Use cubetexture. |
| - _Probes_ | Use reflective probe. |
| **Point Light** | Point/Spot light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Point Light Style** | Point/Spot light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **Back Side Main Light** | water back side light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Back Side Main Light Style** | water back side main light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **Back Side Refraction** | water back side refraction effect. |
| - _Simple_ | Direct display of refraction content without any action. |
| - _Offst_ | Offset the refraction content. |
| **Back Point Light** | water back side Point/Spot light lighting model. |
| - _Blinn-Phong_ | Blinn-Phong |
| **Back Point Light Style** | water back side Point/Spot light lighting style. |
| - _Pixel_ | Calculated in pixels. |
| - _Flat_ | Calculated by model triangle. |
| **AreaClip** | Water area clip method. |
| - _Simple_ | Only supports opaque objects. |