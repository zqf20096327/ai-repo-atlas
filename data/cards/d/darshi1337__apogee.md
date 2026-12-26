# darshi1337/apogee

⭐ 150 · JavaScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展，覆盖网页/视频/PDF/DOCX**

受 Mozilla Orbit 启发的浏览器扩展，对文章、YouTube/Bilibili 视频、PDF/DOCX 文件、播客与粘贴文本生成本地摘要与问答。默认在浏览器内通过 WebGPU（Chromium）或 WebAssembly（Firefox，推理于设备端），可选连接本机 Ollama 或 llama.cpp 的 llama-server（仅限 127.0.0.1 回环），远程 OpenRouter/OpenCode 生成需单独授权。含句子级溯源高亮、37 语言翻译、本地音视频转录、敏感站点缓存排除。以 Chrome Web Store 与 Firefox Add-ons 分发，许可证为 MITNC-1.0（非 OSI 认证）。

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

- WebGPU/WebAssembly 浏览器内推理，本地生成无需账号、后端或 API key
- 本机 Ollama 与 llama-server 回环集成，拒绝非 127.0.0.1 主机
- 摘要要点点击定位源句、本地智能检索问答、37 语言输出
- 音频/视频本地转录（含说话人标签）与播客/RSS 摘要

## 适用场景

- 在浏览器中离线总结文章、PDF 与 DOCX 文件
- 为 YouTube/Bilibili 视频生成分段时间线并跳转关键片段
- 隐私敏感场景下阅读长文档并就地提问
- 把播客、RSS/Atom 与社媒讨论串转为结构化摘要

## 场景标签

`文档问答` `文档解析` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L21: WebAssembly is the default on Firefox and an opt-in fallback on Chromium browsers. It helps on machines without Web
> L53: - **Local by default**: Tokenization, inference, retrieval, and caching happen on your device.

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 125 --> 152
    line [127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145, 146, 147, 149, 150]
```

2026-11-27 127 → 2026-12-26 150（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6a561270194b` · [字段定义](../../DATASET.md)*
