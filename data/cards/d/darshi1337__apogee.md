# darshi1337/apogee

⭐ 146 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：总结网页/视频/PDF/文档**

受 Mozilla Orbit 启发的浏览器扩展，在浏览器内对文章、视频、PDF、DOCX 和粘贴文本生成本地摘要。默认在设备上运行：Chromium 用 WebGPU 走 GPU，Firefox 及回退用 WebAssembly 走 CPU；也支持连接本地 Ollama 或 llama-server。本地生成无需账号与 API key；OpenRouter/OpenCode 远程生成需单独授权。提供 37 种输出语言翻译、时间戳视频大纲、依据句高亮定位，以 Chrome Web Store 与 Firefox Add-ons 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU/WebAssembly 浏览器内推理，模型缓存后可离线运行
- 本地回环连接 Ollama 与 llama-server，拒绝非 127.0.0.1 主机
- YouTube/Bilibili 交互式时间戳大纲，点击跳转关键片段
- 摘要条目点击滚动到原文来源句（Chromium）

## 适用场景

- 在浏览器里离线总结长文章、论文与 PDF，不上传页面内容
- 为 YouTube/Bilibili 视频生成可点击跳转的时间线大纲
- 阅读 Reddit/Hacker News 等讨论串时生成结构化 Markdown 摘要
- 无 GPU 的机器上用 WebAssembly 跑本地摘要

## 场景标签

 · 领域:浏览器工具/内容摘要

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L25: > Apogee summarizes pages, videos, PDFs, DOCX files, and pasted text locally by default. Local generation needs no 
> L37: 2. Open a page, video, PDF, or DOCX file, or paste text into the Apogee popup.

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 113 --> 149
    line [116, 121, 124, 127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 146]
```

2026-11-22 116 → 2026-12-21 146（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0f8bd191022a` · [字段定义](../../DATASET.md)*
