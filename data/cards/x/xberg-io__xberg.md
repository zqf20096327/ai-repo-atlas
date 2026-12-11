# xberg-io/xberg

⭐ 9,681 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**多语言绑定的文档抽取引擎：解析100+格式输出文本/表格/元数据**

以 Rust 为核心、提供 15 种语言绑定的文档智能抽取引擎：对 PDF、Office、图片、音视频、URL、压缩包与源码树执行格式检测、读取、OCR、语音转写与结构化抽取，输出文本、Markdown、HTML、JSON 等 6 种格式。支持库、CLI（14 个命令）、REST API、MCP 服务器、Docker 与 Helm 部署；OCR 可选 Tesseract/PaddleOCR/Candle/VLM 后端，转写基于 Whisper ONNX。部分能力（URL 抓取、转写）需启用 Cargo feature；CPU 即可运行，无需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 112 种文档格式/146 扩展名的抽取，含表格结构与阅读顺序重建
- Whisper ONNX 音视频转写、426 种编程语言的代码智能与语法感知分块
- 本地（Ollama/LM Studio/vLLM）或托管 LLM 的 schema 驱动结构化抽取
- 以库/CLI/REST API/MCP 服务器/Docker 多形态提供，15 种语言绑定

## 适用场景

- 批量把 PDF/Office/扫描件转成 Markdown 或 JSON 供下游处理
- 为 RAG 管线做文档解析与语法感知分块
- 作为 MCP 服务器接入 Claude Desktop/Cursor 做文档抽取
- 对嵌套压缩包做递归解包抽取并防 zip-bomb

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, WebM, and MP4 tracks via Whisper ONNX (tiny → 
> L111: |**OCR on demand**|Tesseract, PaddleOCR, Candle, or VLM backends — fallback chains, confidence scores, language au

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9571 --> 9691
    line [9581, 9583, 9586, 9590, 9594, 9597, 9601, 9603, 9604, 9606, 9611, 9614, 9618, 9622, 9625, 9627, 9631, 9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9681]
```

2026-11-12 9,581 → 2026-12-11 9,681（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7a537dad04da` · [字段定义](../../DATASET.md)*
