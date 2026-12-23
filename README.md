# 音偶 · 可选资源

[舞台曲目 assets-v2](https://github.com/idea007/yinou-assets/releases/tag/assets-v2) · [首版资源 assets-v1](https://github.com/idea007/yinou-assets/releases/tag/assets-v1) · [资源清单](manifest.json)

音偶会在选择曲目、频道或人偶时按需下载相应文件，并在本机校验和缓存。新版安装包保留《卡农》《白键滑梯》和默认人偶。

| 内容 | 文件 | 来源、修改和许可 |
| --- | --- | --- |
| 精选音乐 | 102 个 MP3 | [逐曲说明](MUSIC.md) |
| 环境音 | 13 个 M4A | [录音与混音](AMBIENCE.md) |
| 人偶 | 4 个 VRM | [模型说明](MODELS.md) · [优化记录](samples.json) |

将条目中的 `base` 和 `file` 拼接为下载地址。没有单独指定 `base` 的条目使用清单顶层的 `base`。`size` 以字节计，`sha256` 为文件内容的 SHA-256。每一版资源使用独立的版本链接。

各作品分别适用来源表中的许可。再次使用时，请保留相应的作者、来源、许可和修改说明。
