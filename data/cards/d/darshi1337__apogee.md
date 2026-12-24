# darshi1337/apogee

⭐ 149 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：为阅读内容生成离线摘要**

面向 Chrome/Firefox 用户的浏览器扩展，对文章、视频、PDF、DOCX 及粘贴文本做摘要与问答。默认在浏览器内本地推理：Chromium 走 WebGPU（GPU），Firefox 默认走 WebAssembly（CPU）；高级用户可连接本机 127.0.0.1 上的 Ollama 或 llama-server。首次运行下载模型后可完全离线。远程生成（OpenRouter/OpenCode）需单独授权且默认关闭。无遥测、无后端，本地生成无需账号或 API key。许可为 source-available 的 MITNC-1.0（非 OSI 认证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文章、YouTube/Bilibili 视频、PDF、DOCX、社交帖与粘贴文本的本地摘要
- WebGPU/WebAssembly 浏览器内推理，或本机回环连接 Ollama/llama.cpp
- 摘要要点点击可滚动到原文出处句（Grounding 高亮）
- 37 种输出语言翻译（默认 Helsinki-NLP Opus-MT 引擎）

## 适用场景

- 在浏览器中离线总结长文章、论文 PDF 和文档
- 为 YouTube/Bilibili 视频生成交互式时间戳摘要
- 对 Reddit/Hacker News 等讨论帖提取结构化 Markdown
- 对长文档做本地问答检索

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L25: > Apogee summarizes pages, videos, PDFs, DOCX files, and pasted text locally by default. Local generation needs no 

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 122 --> 149
    line [124, 127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 147]
```

2026-11-25 124 → 2026-12-24 147（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fde5173f0d80` · [字段定义](../../DATASET.md)*
