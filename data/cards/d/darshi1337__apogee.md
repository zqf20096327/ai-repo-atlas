# darshi1337/apogee

⭐ 153 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：摘要网页/视频/PDF/文档**

Firefox/Chrome 浏览器扩展，对文章、YouTube/Bilibili 视频、PDF、DOCX 及粘贴文本生成本地摘要与问答。默认推理在本机运行：Chromium 走 WebGPU，Firefox 默认 WebAssembly；也可连接本机 Ollama 或 llama.cpp 的 llama-server（仅限 127.0.0.1 回环）。远程生成（OpenRouter/OpenCode）需单独授权并使用用户自己的 key。支持 37 种输出语言翻译、句子级溯源高亮、社交帖子解析。通过 Chrome Web Store 与 Firefox Add-ons 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地推理：WebGPU/WebAssembly，无需后端、账号或 API key
- 可连接本机 Ollama 与 llama.cpp llama-server（仅限回环地址）
- 音频/视频在本机转录并带说话人标签
- 摘要要点点击后滚动至页面源句（溯源定位）

## 适用场景

- 在浏览器里离线摘要长文章、PDF 与 DOCX 文件
- 生成带时间戳的 YouTube/Bilibili 视频要点时间线
- 阅读长文档时进行带检索的本地问答
- 把页面内容摘要翻译成 37 种输出语言

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L25: > Apogee summarizes pages, videos, PDFs, DOCX files, and pasted text locally by default. Local generation needs no 
> L53: - **Local by default**: Tokenization, inference, retrieval, and caching happen on your device.

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 126 --> 155
    line [128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 149, 150, 153]
```

2026-11-28 128 → 2026-12-27 153（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `19e2a61acc2e` · [字段定义](../../DATASET.md)*
