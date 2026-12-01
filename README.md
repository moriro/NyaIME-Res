# NyaIME-Res

NyaIME 按需下载资源仓库（模型索引、Rime 方案、分类词库、插件包），用于减小 NyaIME 安装包体积，并在「设置 → 扩展」与「设置 → 词库」中按需拉取。

## 目录结构

- `store/models/index.yaml` — 语音、手写、拍照识别、整句词组等模型目录索引
- `store/rimes/` — Rime 方案索引与扩展方案文件（五笔 86/98 等）
- `store/dictionaries/` — 19 套分类词库（游戏、编程、AI、自然科学、文史、动漫等）与词库更新表
- `store/plugins/` — 插件商店索引与 `.xipk` 插件包

## 致谢与开源协议

本仓库资源与索引结构基于 [CyIME](https://github.com/Cyletix/CyIME) 与 [Rime](https://rime.im/) 开源生态维护，各第三方词库、方案与模型保留其原始开源协议。
