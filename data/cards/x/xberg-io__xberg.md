# xberg-io/xberg

⭐ 9,735 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**给开发者/企业的文档智能引擎：从 100+ 格式提取文本、表格与元数据**

以 Rust 为核心、提供 15 种语言绑定的文档提取引擎：指向 PDF、扫描图、表格、音视频、URL、归档或源码树，返回文本、表格、元数据与结构化数据。支持 OCR（Tesseract/PaddleOCR/Candle/VLM）、Whisper ONNX 语音转录、ML 版面与表格结构模型、NER 与关键词等增强、schema 驱动的结构化抽取。以库、CLI（14 命令）、REST API、MCP 服务器、Docker/Helm 形态运行，CPU 默认。部分能力（URL 抓取、转录、重排）需启用 cargo feature。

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

- 116 种文档格式、152 个扩展名的文本/表格/元数据提取
- OCR 多后端回退链与语音转录（Whisper ONNX tiny→large-v3）
- ML 版面与表格模型（PP-DocLayout-V3、RT-DETR、TATR、SLANet）
- 以库/CLI/REST API/MCP 服务器/Docker 多形态提供，CPU 默认

## 适用场景

- 把 PDF、扫描件、Office 文档批量转成 Markdown 或 JSON 供 RAG 使用
- 对音视频文件做语音转录
- 通过 MCP 服务器把文档提取接入 AI 编码助手
- 从 426 种编程语言的源码树抽取符号与文档注释

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L111: |**OCR on demand**|Tesseract, PaddleOCR, Candle, or VLM backends — fallback chains, confidence scores, language au
> L116: |**Structured extraction**|Schema-driven JSON straight from any document via local (Ollama, LM Studio, vLLM) or ho

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9602 --> 9747
    line [9614, 9618, 9622, 9625, 9627, 9631, 9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722, 9721, 9723, 9728, 9734, 9735]
```

2026-11-25 9,614 → 2026-12-24 9,735（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `52fcccc54412` · [字段定义](../../DATASET.md)*
