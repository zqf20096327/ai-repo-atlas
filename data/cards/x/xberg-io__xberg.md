# xberg-io/xberg

⭐ 9,744 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**给开发者用的多格式文档提取引擎：文本/表格/元数据+OCR/转录**

以 Rust 为核心、通过 FFI 提供 15 种语言绑定的文档智能引擎，从 PDF、Office、图片、音频、URL、压缩包、源代码树等 134 种格式提取文本、表格、元数据与结构化数据。以库、CLI（14 条命令）、REST API、MCP server、Docker/Helm 形式分发。OCR 支持 Tesseract/PaddleOCR/Candle/VLM 后端；音频转录经 Whisper ONNX；结构化抽取可接本地或托管 LLM；默认 CPU 运行，部分能力需启用 Cargo feature flags。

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

- 134 种文档格式/165 扩展名提取，6 种输出格式（文本/Markdown/HTML/JSON 等）
- OCR 多后端（Tesseract/PaddleOCR/Candle/VLM）与 Whisper ONNX 音频转录
- 本地（Ollama/LM Studio/vLLM）或托管 LLM 的 schema 驱动结构化抽取
- 以库/CLI/REST API/MCP server/Docker 多形态分发，15 种语言绑定

## 适用场景

- 批量把 PDF/Office 文档转成 Markdown 供 RAG 流水线使用
- 对扫描件和图片跑 OCR 并提取表格与元数据
- 把会议/播客音频转录为文本
- 给 AI 编码助手或 Claude Desktop 挂文档提取 MCP 工具

## 场景标签

`文档解析` `OCR` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, Ogg, WebM, MPEG, and MP4 tracks via Whisper ON
> L116: |**Structured extraction**|Schema-driven JSON straight from any document via local (Ollama, LM Studio, vLLM) or ho

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9611 --> 9752
    line [9622, 9625, 9627, 9631, 9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722, 9721, 9723, 9728, 9734, 9735, 9738, 9741]
```

2026-11-27 9,622 → 2026-12-26 9,741（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `46cc650ae789` · [字段定义](../../DATASET.md)*
