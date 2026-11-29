# darshi1337/apogee

⭐ 128 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**浏览器内本地 AI 摘要扩展：文章/视频/PDF/DOCX 本地总结**

一款本地优先的浏览器扩展，为网页文章、YouTube/Bilibili 视频、PDF、DOCX 文件与粘贴文本生成摘要与问答。推理在设备上通过 WebGPU 或 WebAssembly 完成，也可连接本机 127.0.0.1 上的 Ollama 或 llama-server；远程生成（OpenRouter/OpenCode）需单独授权并使用用户自己的 key，本地生成无需账户或 API key。功能含带时间戳的视频时间线、句子级来源定位、37 种语言翻译、敏感站点缓存排除。以 Chrome 商店与 Firefox Add-ons 安装包分发。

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

- WebGPU/WebAssembly 浏览器内推理，本地生成无需后端、API key 或云账户
- 可选连接本机 Ollama 或 llama-server（仅限 127.0.0.1 回环）
- 摘要要点点击定位到页面原文句子，支持 37 种输出语言翻译
- 可选 OpenRouter/OpenCode 远程生成，需逐项单独授权

## 适用场景

- 阅读长文章或论文 PDF 时在浏览器内直接生成本地摘要
- 看 YouTube/Bilibili 视频时点击时间线跳转关键片段
- 对 Reddit/Hacker News 等讨论帖生成结构化 Markdown 摘要
- 不希望页面内容上传云端、需要离线摘要能力的场景

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L23: For power users, Apogee also talks straight to a local Ollama instance over `127.0.0.1`. It also talks to a `llama-
> L25: > Apogee summarizes pages, videos, PDFs, DOCX files, and pasted text locally by default. Local generation needs no 

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 92 --> 131
    line [95, 96, 98, 99, 100, 101, 96, 102, 103, 104, 105, 106, 107, 108, 114, 116, 121, 124, 127, 128, 128]
```

2026-10-27 95 → 2026-11-29 128（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e3eff3a5b023` · [字段定义](../../DATASET.md)*
