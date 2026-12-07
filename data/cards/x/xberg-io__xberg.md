# xberg-io/xberg

⭐ 9,663 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**给开发者提供 100+ 格式文档的文本/表格/元数据抽取与 OCR**

以 Rust 为核心的文档抽取引擎，从 PDF、Office、图片、音频、网页、压缩包、源码树等 112 种格式中提取文本、表格、元数据与结构化数据；支持 Tesseract/PaddleOCR 等 OCR 后端、Whisper ONNX 语音转录、布局与表格结构模型、嵌入与摘要等增强能力。提供 15 种语言绑定，可以库、CLI、REST API、MCP 服务器、Docker/Helm 形式运行，CPU 即可运行。部分能力（URL 抓取、转录、重排）需通过 Cargo feature 启用。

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

- 112 种文档格式、146 种扩展名，含 MIME 智能检测与递归压缩包抽取
- OCR 支持多后端回退链（Tesseract/PaddleOCR/Candle/VLM）与置信度评分
- 音频/视频经 Whisper ONNX 转录（tiny 至 large-v3）
- 6 种输出格式与 15 种语言绑定，另有 CLI、REST API、MCP 服务器形态

## 适用场景

- 把 PDF/Office/扫描件批量转成 Markdown 或 JSON 用于下游处理
- 为 RAG 流水线做语法感知的代码与文档分块
- 部署 REST API 或 Docker 服务统一处理全公司的文档抽取
- 通过 MCP 服务器让编码助手调用文档抽取工具

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, WebM, and MP4 tracks via Whisper ONNX (tiny → 
> L111: |**OCR on demand**|Tesseract, PaddleOCR, Candle, or VLM backends — fallback chains, confidence scores, language au

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 9419 --> 9685
    line [9441, 9565, 9574, 9578, 9581, 9583, 9586, 9590, 9594, 9597, 9601, 9603, 9604, 9606, 9611, 9614, 9618, 9622, 9625, 9627, 9631, 9637, 9650, 9655, 9657, 9660, 9663]
```

2026-11-07 9,441 → 2026-12-07 9,663（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `80c13b2ea305` · [字段定义](../../DATASET.md)*
