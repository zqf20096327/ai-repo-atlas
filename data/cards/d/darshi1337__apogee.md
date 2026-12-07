# darshi1337/apogee

⭐ 130 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：文章/视频/PDF/DOCX 离线总结**

受 Mozilla Orbit 启发的浏览器扩展，对文章、视频（含 Bilibili）、PDF、DOCX 及粘贴文本生成本地摘要与问答。生成通过 WebGPU（Chromium）或 WebAssembly（Firefox 默认）在设备端运行，也可连接本机 127.0.0.1 上的 Ollama 或 llama.cpp llama-server；远程生成（OpenRouter/OpenCode）需单独授权。本地使用无需账号与 API key，无遥测后端；敏感站点不入盘缓存。通过 Chrome Web Store 与 Firefox Add-ons 安装。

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

- 设备端推理：WebGPU / WebAssembly，本地生成无需后端与 API key
- 支持本地 Ollama 与 llama.cpp llama-server 回环连接（仅限 127.0.0.1）
- 覆盖文章、YouTube/Bilibili 视频、PDF/DOCX 等文档与社媒讨论串
- 37 种输出语言翻译及摘要要点到原文的句子定位

## 适用场景

- 在浏览器中离线总结文章、PDF 或 DOCX 文件
- 生成 YouTube/Bilibili 视频的时间戳要点并跳转关键片段
- 对 Reddit、Hacker News 等讨论串提取结构化 Markdown 并提问
- 不联网、不上传页面内容的前提下做隐私敏感页面的摘要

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 93 --> 133
    line [96, 102, 103, 104, 105, 106, 107, 108, 114, 116, 121, 124, 127, 128, 129, 130, 129, 130]
```

2026-11-07 96 → 2026-12-07 130（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `47f81db32dc8` · [字段定义](../../DATASET.md)*
