# darshi1337/apogee

⭐ 172 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/darshi1337/apogee) · [官网](https://darshi1337.github.io/apogee/) · 个人维护

**浏览器扩展：为网页/视频/PDF/文档生成默认本地的 AI 摘要**

受 Mozilla Orbit 启发的浏览器扩展（Chrome Web Store 与 Firefox Add-ons 可安装），对文章、视频、PDF、DOCX 及粘贴文本做摘要。浏览器内推理用 WebGPU（Chromium）或 WebAssembly（Firefox 默认），无需后端、API key 或云账号；也可经 127.0.0.1 回环连接自建 Ollama 或 llama-server。另提供智能检索问答、依据句高亮、37 语言翻译、本地音视频转录与多格式导出。许可证为 MITNC-1.1（非 OSI 认证）。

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

- WebGPU/WebAssembly 浏览器内本地推理，首次缓存后可离线运行
- 经 127.0.0.1 回环连接本地 Ollama/llama-server，拒绝其他主机
- 依据句高亮与本地段落检索问答（Ask Q&A）
- 37 输出语言翻译（Opus-MT 或 LLM）与本地音视频转录

## 适用场景

- 阅读长文章或 PDF 时生成离线摘要
- 总结 YouTube/Bilibili 视频并跳转关键时间点
- 用本地 Ollama 模型总结文档而不上传内容
- 为播客与 RSS/Atom 订阅源生成条目摘要

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: A local-by-default AI summarizer in your browser for articles, videos, PDFs, DOCX files, and pasted text. It runs on
> L19: Apogee is an AI browser assistant for articles, videos, emails, and more. In-browser generation uses your GPU with 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fe4e93836794` · [字段定义](../../DATASET.md)*
