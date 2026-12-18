# darshi1337/apogee

⭐ 145 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**本地优先的浏览器 AI 摘要扩展：文章/视频/PDF 就地总结**

受 Mozilla Orbit 启发的浏览器扩展，对文章、网页、YouTube/Bilibili 视频、PDF、DOCX 与粘贴文本生成摘要与问答。推理默认在设备端完成：Chromium 走 WebGPU（GPU），Firefox 默认 WebAssembly（CPU）；可选连接本机 Ollama 或 llama.cpp 的 llama-server（仅限 127.0.0.1 回环）；远程 OpenRouter/OpenCode 生成需用户单独勾选同意。功能含句子级溯源高亮、智能检索问答、37 种语言翻译输出、仅提取文本模式。通过 Chrome Web Store 与 Firefox Add-ons 安装，MIT 许可，无遥测后端。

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

- 本地优先：分词、推理、检索、缓存均在设备端，无需 API key 或账号
- WebGPU/WebAssembly 浏览器内推理，可连本机 Ollama 与 llama-server（仅回环地址）
- 摘要要点点击后滚动定位到源句子的溯源高亮
- 37 种输出语言翻译，默认 Helsinki-NLP Opus-MT 引擎

## 适用场景

- 阅读长文章或论文时在浏览器内直接生成本地摘要
- 看 YouTube/Bilibili 视频时生成交互式时间轴并跳转关键片段
- 对 PDF/DOCX 等本地文档提问并保持上下文检索
- 无网络或注重隐私的环境下离线总结网页内容

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L19: Apogee is an AI browser assistant for articles, videos, emails, and more. In-browser generation uses your GPU with 

## 星数曲线

```mermaid
xychart-beta
    title "darshi1337/apogee 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 105 --> 148
    line [108, 114, 116, 121, 124, 127, 128, 129, 130, 129, 130, 129, 132, 136, 138, 145]
```

2026-11-19 108 → 2026-12-18 145（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5401eaf30395` · [字段定义](../../DATASET.md)*
