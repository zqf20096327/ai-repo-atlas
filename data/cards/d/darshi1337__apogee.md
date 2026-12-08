# darshi1337/apogee

⭐ 129 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器扩展：为网页、视频、PDF 等内容做 AI 摘要**

浏览器扩展，默认在本地对文章、视频、PDF、DOCX 和粘贴文本生成摘要与问答。推理路径包括 Chromium 的 WebGPU、各浏览器的 WebAssembly，以及通过 127.0.0.1 连接本地 Ollama 或 llama-server；远程生成（OpenRouter/OpenCode）需单独授权并使用用户自己的 key。另提供句子级来源高亮、37 种语言翻译、无 AI 的纯文本提取。通过 Chrome Web Store 与 Firefox Add-ons 安装，无遥测与后端。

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

- 本地默认推理：WebGPU/WASM 浏览器内运行，无需后端与 API key
- 支持本地 Ollama 与 llama.cpp（llama-server）的 loopback 连接
- 支持文章、YouTube/Bilibili 视频、PDF/DOCX、社交线程与选中文本
- 摘要要点可点击定位到原文来源句；37 种输出语言翻译

## 适用场景

- 在浏览器中离线总结长文章、PDF 和文档
- 为 YouTube/Bilibili 视频生成分段时间线并跳转关键片段
- 对 Reddit、Hacker News 等讨论帖做结构化阅读
- 不联网上传内容的前提下对页面内容提问

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L19: Apogee is an AI browser assistant for articles, videos, emails, and more. In-browser generation uses your GPU with 
> L25: > Apogee summarizes pages, videos, PDFs, DOCX files, and pasted text locally by default. Local generation needs no 

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 100 --> 132
    line [102, 103, 104, 105, 106, 107, 108, 114, 116, 121, 124, 127, 128, 129, 130, 129, 130, 130]
```

2026-11-08 102 → 2026-12-08 130（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4229d9209ffc` · [字段定义](../../DATASET.md)*
