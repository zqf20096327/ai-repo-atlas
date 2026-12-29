# n4ze3m/page-assist

⭐ 8,402 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/n4ze3m/page-assist) · [官网](https://chromewebstore.google.com/detail/page-assist-a-web-ui-for/jfgfiigpkhlkbnfnbobbkinehhfdhndo) · 个人维护

**连接本地 AI 模型的浏览器扩展：侧边栏与网页 UI 对话**

开源浏览器扩展，为本地运行的 AI 模型提供侧边栏和 Web UI，可在任意网页上与模型交互，并支持与当前网页内容对话。支持 Chromium 系浏览器与 Firefox，官方渠道提供 Chrome/Firefox/Edge 商店安装包，也可用 Bun 从源码构建加载。本地 AI 提供方包括 Ollama、Chrome AI（Gemini Nano）及任何 OpenAI API 兼容端点。声明不收集个人数据，数据存储在浏览器本地，仅分享功能会与服务器通信且可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意网页可打开侧边栏与本地模型对话，支持 Chat With Webpage
- 支持 Ollama、Chrome AI（Gemini Nano）与 OpenAI API 兼容端点
- Chrome/Firefox/Edge 商店安装包，另可 Bun 源码构建
- 丰富的可自定义键盘快捷键（侧边栏、Web UI、聊天模式切换）

## 适用场景

- 在浏览网页时随时向本地模型提问
- 针对当前网页内容进行提问与总结
- 用 LM Studio 等 OpenAI 兼容端点作为聊天后端

## 场景标签

`聊天机器人` `文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Page Assist is an open-source browser extension that provides a sidebar and web UI for your local AI model. It allow
> L141: ## Local AI Provider
> L147: - OpenAI API Compatible endpoints (like LM Studio, llamafile etc.)

## 星数曲线

```mermaid
xychart-beta
    title "n4ze3m/page-assist 星数(近 21 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8364 --> 8405
    line [8367, 8371, 8375, 8377, 8375, 8376, 8379, 8383, 8382, 8381, 8380, 8384, 8383, 8385, 8388, 8390, 8396, 8399, 8401, 8402, 8402]
```

2026-11-30 8,367 → 2026-12-29 8,402（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `ad5373d575d7` · [字段定义](../../DATASET.md)*
