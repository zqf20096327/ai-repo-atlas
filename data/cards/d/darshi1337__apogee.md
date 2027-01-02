# darshi1337/apogee

⭐ 167 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展，覆盖网页/视频/PDF**

Apogee 是一款离线优先的浏览器扩展（Chrome 商店与 Firefox Add-ons 均可安装），对文章、视频、PDF、DOCX 及粘贴文本生成本地摘要。浏览器内推理用 WebGPU（Chromium）或 WebAssembly（默认 Firefox），也可连接本机 127.0.0.1 上的 Ollama 或 llama-server；远程生成需单独授权并使用用户自己的 OpenRouter/OpenCode 密钥。支持 37 种输出语言翻译、带句级溯源高亮、问答检索与多种格式导出；本地生成无需账号、API key 或后端，无遥测。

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

- 本地默认推理：WebGPU/WebAssembly，或回环连接本机 Ollama/llama-server
- 摘要含溯源句高亮，点击跳转到原文段落（Chromium）
- 支持 YouTube/Bilibili 时间线、播客与 RSS/Atom 摘要、音视频本地转录
- 37 种输出语言翻译，可选 Helsinki-NLP Opus-MT 引擎

## 适用场景

- 在浏览器中本地总结文章、PDF 和文档而不上传内容
- 为 YouTube/Bilibili 视频生成分段时间线并跳转关键点
- 对长文档做本地检索问答
- 离线环境下使用已缓存模型做摘要

## 场景标签

`文档问答` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L19: Apogee is an AI browser assistant for articles, videos, emails, and more. In-browser generation uses your GPU with 
> L23: For power users, Apogee also talks straight to a local Ollama instance over `127.0.0.1`. It also talks to a `llama-

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 126 --> 170
    line [129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 149, 150, 153, 155, 166, 167, 167]
```

2026-12-03 129 → 2027-01-02 167（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `58124aa1352c` · [字段定义](../../DATASET.md)*
