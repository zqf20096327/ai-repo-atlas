# darshi1337/apogee

⭐ 147 · JavaScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：网页/视频/PDF/文档离线总结**

浏览器扩展，默认本地运行：文章、YouTube/Bilibili 视频、PDF、DOCX 及粘贴文本的摘要与问答。浏览器内推理用 WebGPU（Chromium）或 WebAssembly（Firefox 默认），也可通过 127.0.0.1 回环连接自建的 Ollama 或 llama.cpp 服务器；远程生成（OpenRouter/OpenCode）需单独授权并使用用户自己的密钥。支持 37 种输出语言翻译、摘要要点到原文的定位高亮、仅提取文本的 Copy text 功能。无账号、无遥测、本地生成无需 API key。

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

- 浏览器内本地推理：WebGPU/WebAssembly，离线可用，无需 API key 与后端
- 支持本地 Ollama 与 llama.cpp（仅限 127.0.0.1 回环连接）
- 覆盖文章、视频时间线、PDF/DOCX/网页摘要与本地检索问答
- 摘要要点点击定位原文段落（Grounded Passage Highlighting）

## 适用场景

- 在浏览器里离线总结网页文章、PDF 和 DOCX 文件
- 为 YouTube/Bilibili 视频生成分段时间线并跳转关键节点
- 对 Reddit、Hacker News 等讨论帖做结构化摘要
- 不联网不上传的前提下对长文档提问

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L19: Apogee is an AI browser assistant for articles, videos, emails, and more. In-browser generation uses your GPU with 
> L25: > Apogee summarizes pages, videos, PDFs, DOCX files, and pasted text locally by default. Local generation needs no 

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 119 --> 149
    line [121, 124, 127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 147]
```

2026-11-24 121 → 2026-12-23 147（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `64cfbceac75f` · [字段定义](../../DATASET.md)*
