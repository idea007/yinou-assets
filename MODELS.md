# VRM 示例与导入范围

[Vita.vrm](https://github.com/idea007/yinou-assets/releases/download/assets-v1/Vita.vrm) 是 pixiv Inc. 的 [β Ver AvatarSample_3](https://hub.vroid.com/en/characters/6193066630030526355/models/3525604181073039892)。[VRoid 官方说明](https://vroid.pixiv.help/hc/en-us/articles/360014900113-%CE%B2-Ver-AvatarSample-3)将其标为 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。原始文件来自 [madjin/vrm-samples 的公开镜像](https://github.com/madjin/vrm-samples/blob/master/vroid/beta/Vita.vrm)，其 SHA-256 与 [Vita 校验记录](https://www.duskengine.com/docs/articles/repository-tools-art-source-readme.html)一致。当前随附文件已经合批优化，保留内嵌的 CC0 元数据。

- 原始文件及优化版的 SHA-256 记录在 [samples.json](samples.json)，供本机和移动端打包核对。
- 优化后的文件大小为 14,337,336 字节，格式为 VRM 0.0。
- 54 个人形骨骼映射，18,681 个顶点，26,130 个三角形，16 张基础颜色贴图

## 其他随附角色

角色由 pixiv Inc. 的 VRoid Project 制作。随附文件经过同样的合批优化，原始模型的作者、许可和贴图数据均保留。

### 官方校服版

三款校服版从 VRoid Hub 的各模型页面下载。页面允许个人和企业商用、修改和再分发，无需署名。服装贴图的条款见 [Welcome School Uniform 2019](https://vroid.booth.pm/items/1305126)。

| 文件 | 官方下载与许可 |
| --- | --- |
| [校服 Shibu.vrm](https://github.com/idea007/yinou-assets/releases/download/assets-v1/school-Shibu.vrm) | [VRoid Hub](https://hub.vroid.com/en/characters/675572020956181239/models/7175071267176594918) |
| [校服 Victoria.vrm](https://github.com/idea007/yinou-assets/releases/download/assets-v1/school-Victoria.vrm) | [VRoid Hub](https://hub.vroid.com/en/characters/2792872861023597723/models/9138892883072488102) |
| [校服 Vivi.vrm](https://github.com/idea007/yinou-assets/releases/download/assets-v1/school-Vivi.vrm) | [VRoid Hub](https://hub.vroid.com/en/characters/945152946522067123/models/3383751442912063017) |

## 首版模型合批优化

四个角色使用 Blender 5.3.1 和 VRM Add-on for Blender 4.10.5 重新导出，按导出的材质分组将原始网格的三角形索引合并。用原 VRM 的顶点、蒙皮权重、骨架、表情与弹簧骨骼数据，以及原始材质和贴图构造最终 VRM，以维持支撑脚和视觉效果。所有模型保持原来的三角形数量及半透明材质的绘制顺序。

| 模型 | 优化前绘制批次 | 优化后绘制批次 | 三角形 |
| --- | ---: | ---: | ---: |
| Vita | 82 | 16 | 26,130 |
| 校服 Vivi | 97 | 18 | 26,471 |
| 校服 Victoria | 79 | 18 | 29,565 |
| 校服 Shibu | 65 | 17 | 34,395 |
