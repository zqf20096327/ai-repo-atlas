# xberg-io/xberg

⭐ 9,754 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**给开发者用的多格式文档提取引擎：文本、表格、OCR 与元数据**

以 Rust 为核心、提供 15 种语言绑定的文档智能引擎，支持 136 种文档格式（167 个扩展名）的内容提取，输出纯文本、Markdown、HTML、JSON 等 6 种格式。功能涵盖格式检测、OCR（Tesseract/PaddleOCR 等）、音频转录（Whisper ONNX）、布局与表格结构重建、代码语法分析与嵌入生成。可作为库、CLI（14 个命令）、REST API、MCP 服务器运行，另有 Docker 镜像与 Helm chart，默认 CPU 运行。部分能力（URL 抓取、转录等）需启用 Cargo feature。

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

- 136 种文档格式提取，6 种输出格式（文本/Markdown/HTML/JSON 树等）
- OCR 多后端（Tesseract/PaddleOCR/Candle/VLM）与 Whisper ONNX 音频转录
- 本地（Ollama/LM Studio/vLLM）或托管 LLM 的 schema 驱动结构化抽取
- 库、CLI、REST API、MCP 服务器四种运行形态，默认 CPU 无需 GPU

## 适用场景

- 把 PDF、Office、扫描件批量转成 Markdown 或结构化 JSON
- 为 RAG 管道做文档解析、语法感知分块与嵌入
- 通过 MCP 服务器把文档提取能力接入编码助手
- 音频/视频文件的语音转文本处理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, Ogg, WebM, MPEG, and MP4 tracks via Whisper ON
> L116: |**Structured extraction**|Schema-driven JSON straight from any document via local (Ollama, LM Studio, vLLM) or ho

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 9619 --> 9766
    line [9631, 9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722, 9721, 9723, 9728, 9734, 9735, 9738, 9741, 9744, 9746, 9754]
```

2026-12-01 9,631 → 2026-12-31 9,754（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `331956ce01ec` · [字段定义](../../DATASET.md)*
