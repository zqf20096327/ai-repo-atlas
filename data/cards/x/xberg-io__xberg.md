# xberg-io/xberg

⭐ 9,721 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**从 100+ 文档格式提取文本/表格/元数据的多语言引擎**

以 Rust 为核心的文档抽取引擎，覆盖 112 种格式与 146 种扩展名，输出文本、Markdown、HTML、JSON 等格式。功能包括格式检测、OCR（Tesseract/PaddleOCR/Candle/VLM 后端）、音频视频语音转写（Whisper ONNX）、代码符号抽取与版面/表格结构重建，另支持 URL 抓取与嵌套归档递归解包。以库、CLI（14 条命令）、REST API、MCP 服务器与 Docker/Helm 形式分发，提供 15 种语言绑定。部分能力（URL 抓取、转写、布局模型）需开启 Cargo feature。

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

- 112 种文档格式、426 种编程语言的文本/表格/元数据抽取
- OCR 多后端回退链与语音转写（Whisper ONNX）
- 15 种语言绑定，可作库/CLI/REST API/MCP 服务器运行
- Schema 驱动的结构化 JSON 抽取，接本地或托管 LLM

## 适用场景

- 批量把 PDF/Office/扫描件转成 Markdown 或 JSON 供下游处理
- 为 RAG 管道做语法感知分块与代码符号抽取
- 通过 MCP 服务器在 Claude Desktop/Cursor 中调用文档抽取
- 部署 REST API 服务统一处理多格式文档入库

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, WebM, and MP4 tracks via Whisper ONNX (tiny → 
> L116: |**Structured extraction**|Schema-driven JSON straight from any document via local (Ollama, LM Studio, vLLM) or ho

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9593 --> 9733
    line [9604, 9606, 9611, 9614, 9618, 9622, 9625, 9627, 9631, 9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722, 9721]
```

2026-11-21 9,604 → 2026-12-20 9,721（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88f6c7378839` · [字段定义](../../DATASET.md)*
