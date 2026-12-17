Forward+ 的 clustered forward shading 中 UBO 的动态索引性能相当差，片元着色器里光花在读上就消耗了我五六七八九十帧（不同的低端机）。我打算减少 UBO 的读，用 2d tiled forward shading 代替 3d clustered. 一直卡在如何能在不自定义 URP 的情况下实现之

如果基于 Forward 实现，Runtime/ForwardLights.cs:529 会关闭 _CLUSTER_LIGHT_LOOP 全局 keyword，要覆盖它我只找到添加一个 URP Renderer Feature 这条路。

发现 hack 过多，还不如直接自定义 URP。