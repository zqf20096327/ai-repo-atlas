# darshi1337/apogee

⭐ 146 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：在页面内总结文章/视频/PDF**

一款离线优先的浏览器扩展，对网页文章、YouTube/Bilibili 视频、PDF、DOCX、邮件和粘贴文本生成摘要与问答。默认在本机运行：Chromium 下用 WebGPU 走 GPU，Firefox 及回退场景用 WebAssembly 走 CPU；高级用户可连本机 127.0.0.1 上的 Ollama 或 llama-server。本地生成无需账号、后端或 API key；OpenRouter/OpenCode 远程生成需单独同意。支持 37 种输出语言翻译、来源句高亮定位、敏感站点排除缓存。通过 Chrome Web Store 与 Firefox Add-ons 安装，MIT 许可。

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

- WebGPU/WebAssembly 浏览器内推理，本地生成无需 API key 与账号
- 本机 loopback 接入 Ollama 与 llama.cpp llama-server
- 摘要要点点击跳转页面来源句（grounding 高亮）
- 37 种输出语言翻译与敏感站点排除缓存

## 适用场景

- 阅读长文章或 arXiv 论文时生成摘要并定位原文
- 总结 YouTube/Bilibili 视频并跳转关键时间点
- 本地解析 PDF/DOCX 并就内容提问
- 需要隐私本地推理的邮件与讨论帖摘要

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L53: - **Local by default**: Tokenization, inference, retrieval, and caching happen on your device.

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 105 --> 148
    line [108, 114, 116, 121, 124, 127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 145]
```

2026-11-20 108 → 2026-12-19 145（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2126bfc5da6b` · [字段定义](../../DATASET.md)*
