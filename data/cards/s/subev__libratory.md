# subev/libratory

⭐ 156 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/subev/libratory) · [官网](https://libratory.dev) · 个人维护

**本机运行的书籍实验室：自有 PDF 转 M4B 有声书与双语版**

一个本地优先的书库应用，把用户自有的 PDF（或 DRM-free EPUB）整理成带章节标记的 M4B 有声书、页面上高亮跟读的书，以及逐句对照的双语版本。章节检测先用规则再可选 AI 模型；OCR 提供 Tesseract/Surya 与可选云视觉模型；TTS 本地引擎（如 Kokoro）在 GPU/CPU 上运行，翻译、改写、清理、摘要与问答可接 Ollama 或 LM Studio，云 API 为自愿开启。提供带引用来源的库内问答助手、MCP 服务器与 JSON API，另有 Hacker News 转播客脚本。许可为 PolyForm Noncommercial 1.0.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 转带章节标记的 M4B 有声书与逐句高亮跟读书
- 翻译/改写/摘要等 AI 功能默认走本地（Ollama/LM Studio 自动发现），云 API 自愿开启
- 带可点击引用来源的库内语义+全文混合搜索助手（BGE-M3）
- MCP 服务器与 JSON API，代理或脚本可端到端生成有声书

## 适用场景

- 把自己手里的 PDF 书做成可在播放器里显示章节的有声书
- 做双语文本并配双语音频用于语言学习跟读
- 在本地对整库书籍做带出处的问答与笔记
- 通过 MCP 让编码代理把 PDF 路径直接变成有声书

## 场景标签

`语音合成` `RAG` `OCR` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L4:  Turn the PDFs you already own into chapter-marked audiobooks — on your own machine, offline-first.
> L15: Take a book apart, clean up the OCR, translate or rewrite a chapter, pick a voice, and put it back together as an M
> L28: - **Assistant** — a panel beside every page that searches the *content* of every book with citations you can click 

## 星数曲线

```mermaid
xychart-beta
    title "subev/libratory 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 147 --> 157
    line [148, 149, 150, 151, 152, 153, 154, 155, 156, 156]
```

2026-11-28 148 → 2026-12-27 156（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `bdec6d73ed63` · [字段定义](../../DATASET.md)*
