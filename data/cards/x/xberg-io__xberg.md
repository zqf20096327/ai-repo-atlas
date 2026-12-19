# xberg-io/xberg

⭐ 9,722 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**多语言文档智能提取引擎：从 112 种格式抽取文本/表格/元数据**

以 Rust 为核心的文档内容提取引擎，输入 PDF、Office、扫描图像、音频、URL、压缩包或源码树，输出文本、Markdown、HTML、JSON 等结构化结果，覆盖格式检测、OCR（Tesseract/PaddleOCR/Candle/VLM）、语音转录（Whisper ONNX）、布局与表格结构重建、代码符号抽取和嵌入生成。提供 15 种语言绑定，可作为库、CLI（14 个命令）、REST API 或 MCP 服务器运行；部分能力（URL 抓取、转录、布局）需启用 Cargo feature。CPU 默认即可运行。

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

- 112 种文档格式/146 个扩展名的提取，含 MIME 智能检测
- OCR 多后端回退链与置信度评分，支持语言自动检测
- 音频/视频语音转录（Whisper ONNX，tiny→large-v3）
- 15 种语言绑定，支持库/CLI/REST API/MCP/Docker/Helm 形态

## 适用场景

- 为 RAG 管线批量提取文档与源码的语法感知分块
- 扫描件与图片的 OCR 文本化
- 构建统一的文档提取 API 服务
- 通过 MCP 将文档提取接入编码助手

## 场景标签

`文档解析` `OCR` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L87: **The fast, precise document-intelligence engine — for every language.**
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, WebM, and MP4 tracks via Whisper ONNX (tiny → 
> L111: |**OCR on demand**|Tesseract, PaddleOCR, Candle, or VLM backends — fallback chains, confidence scores, language au

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9592 --> 9733
    line [9603, 9604, 9606, 9611, 9614, 9618, 9622, 9625, 9627, 9631, 9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722]
```

2026-11-20 9,603 → 2026-12-19 9,722（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `18928827bb5e` · [字段定义](../../DATASET.md)*
