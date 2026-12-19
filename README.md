# Z-Pilot 尼康优化校准配方目录

[打开订阅文件](https://raw.githubusercontent.com/zhangwz-lib/z-pilot-recipes/main/recipes.json) · [浏览目录](./recipes.json)

在 Z-Pilot Android 0.3.0 中打开「优化校准配方库 → 导入」，添加以下 JSON 订阅地址。以后在「我的订阅」中手动刷新。

```text
https://raw.githubusercontent.com/zhangwz-lib/z-pilot-recipes/main/recipes.json
```

首次发布共收录 164 项。可下载的 14 项已经过文件摘要和格式检查，尚未完成 Z30 机身验证。其余 150 项使用 4900 曲线头，标记为 `review`，仅用于浏览。首版 App 的「在线」页面已包含这批条目，订阅用于获取后续更新。

建议先在可联网时下载喜欢的配方，再连接相机热点。写入会覆盖选定的 C1–C9 槽位，请先备份重要设置。白平衡建议需另行设置，模拟预览与机身成片会有差异。

## 来源

| 作者项目 | 条目 | 说明 |
| --- | ---: | --- |
| [dyno-nexsoft](https://github.com/dyno-nexsoft/Custom-Picture-Control) | 9 | NCP，附作者样片链接 |
| [terudoru](https://github.com/terudoru/z7_presets) | 4 | 传统 NP3 |
| [phddy](https://github.com/phddy/nikon-recipes) | 1 | NCP |
| [vpedabal](https://github.com/vpedabal/Nikon_picturecontrol) | 150 | 仅浏览 |

仓库只提供索引、链接和使用说明。原始文件与样片由作者托管，使用及再分发请遵守各自的许可。Z-Pilot 为独立项目。

## 目录字段

`version` 为目录格式版本，`items` 为配方数组。每项提供名称、基础风格、来源、原始文件链接和 SHA-256 摘要。部分项目附场景、白平衡建议和样片链接。下载地址固定至作者仓库的具体提交。若摘要不符，请暂停使用该文件。
