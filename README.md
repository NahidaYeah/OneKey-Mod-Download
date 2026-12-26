# OneKey Mod Download

搜索 Modrinth 模组、收藏后按相同的 Minecraft 游戏版本与加载器一键批量下载的纯静态站点。

线上地址：<https://nahidayeah.github.io/OneKey-Mod-Download/>

## 功能

- 搜索 Modrinth 模组：按游戏版本 / 加载器筛选，支持下载量、相关度、关注数、最新发布、最近更新排序与分页。
- 收藏多组模组（保存在浏览器 `localStorage`）。
- 一键下载全部：为每个收藏模组匹配所选游戏版本 + 加载器下最新的可下载版本（优先正式版，其次测试版 / 内测版），逐个触发下载，并显示每项结果。
- 模组详情：简介、外链、指定版本与加载器下的版本文件列表，支持单文件下载。
- 无需 API Key，纯前端直接调用 Modrinth 官方 API（v2）。
- 深色 OLED 界面（App Shell 工具布局），适配桌面与移动端，支持键盘焦点与减少动效。

## 使用

1. 打开站点 <https://nahidayeah.github.io/OneKey-Mod-Download/>。
2. 在顶部选择目标游戏版本与加载器，搜索并点击星标收藏模组。
3. 进入“收藏夹”，点击“一键下载全部”，站点会为每个收藏模组匹配该版本 + 加载器下最新的可下载版本并逐个触发下载。

批量下载会连续触发浏览器下载；若浏览器询问“是否允许下载多个文件”，请选择允许。

## 说明与限制

- 纯前端静态页，无后端、无密钥；数据来自 Modrinth 官方 API（<https://docs.modrinth.com/api/>）。
- 收藏模组没有所选版本 / 加载器的文件时，会标记缺失并跳过。
- 加载器选择“全部加载器”时，将取该游戏版本下任意加载器的最新版本，可能不适用于你的整合包，建议选定加载器。
- 收藏夹仅保存在当前浏览器的 `localStorage` 中。
- 非 Modrinth 官方产品。

## 本地运行

直接用浏览器打开 `index.html`，或在本目录运行：

```bash
python -m http.server 8765
```

然后访问 <http://127.0.0.1:8765/>。

## 相关站点

- [Minecraft Mod Creator](https://nahidayeah.github.io/Minecraft-Mod-Creator/)
