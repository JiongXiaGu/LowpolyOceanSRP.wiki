<details>
<summary>Version 1.5.1, Time 20191012</summary>
<p>

* 移除 _OceanRenderer_ 手动指定渲染内容, 现在变为自动获取.
* 优化部分功能.
* 更新示例场景.

</p>
</details>

<details>
<summary>Version 1.5.0, Time 20190901</summary>
<p>

* 添加对移动设备的支持和优化着色器.
* 更新到 Unity 2019.2 , LWRP 6.9.1 .
* 重构 水面效果系统(LOD), 添加了 "OceanSurfaceEffect" 组件替换 "OceanLevel" 组件, 添加了单个效果贴图的支持(之前是Texture2DArray).
* 统一 Gerstner Wave 计算代码, 添加 Gerstner Wave 快捷创建工具.
* 添加水平面反射工具.
* 更新浮力代码.
* 添加和更新示例场景.
* 移除 "Foam sphere" 模式.
* 移除 "焦散(Caustics)的单个图片" 模式, 现在只能创建 Texture2DArray 格式的焦散动画.
* 改变了着色器目录结构.

</p>
</details>

<details>
<summary>Version 1.4.3, Time 20190731</summary>
<p>

* 修复在 OpenGL 无法运行的问题.

</p>
</details>

<details>
<summary>Version 1.4.2, Time 20190724</summary>
<p>

* 修复环境光.
* 更新示例的天空盒反射.

</p>
</details>

<details>
<summary>Version 1.4.1, Time 20190709</summary>
<p>

* 添加水体散射效果.
* 更新着色器支持 [SRP Batcher](https://blogs.unity3d.com/2019/02/28/srp-batcher-speed-up-your-rendering/).
* 添加天空盒渲染示例. 
* 更新了示例场景.

</p>
</details>

<details>
<summary>Version 1.4.0, Time 20190701</summary>
<p>

* 添加[层次系统](Level-system-cn),可以实现自定义的海浪和涟漪效果.
* 修改了水底效果遮罩,现在能更好的支持无限大的场景了.
* 修改了浮力代码.

</p>
</details>

<details>
<summary>Version 1.3.2, Time 20190522</summary>
<p>

* 向水底雾效果添加 向阳光效果.

</p>
</details>

<details>
<summary>Version 1.3.1, Time 20190509</summary>
<p>

* 添加太阳光照模式.

</p>
</details>

<details>
<summary>Version 1.3.0, Time 20190505</summary>
<p>

* 升级为 轻型管道(LWRP), 并重写所有代码.

</p>
</details>