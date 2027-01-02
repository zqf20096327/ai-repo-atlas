# xberg-io/xberg

⭐ 9,763 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**给开发者的多格式文档智能引擎：从144种格式提取文本/表格/元数据**

以 Rust 为核心、通过 FFI 提供 15 种语言绑定的文档提取引擎，覆盖 PDF、Office、图片、HTML、邮件、电子书、压缩包、源码树与 URL 等 144 种格式（175 扩展名），输出文本、Markdown、HTML、JSON 等 6 种格式。内置 MIME 检测、OCR（Tesseract/PaddleOCR/Candle/VLM 后端）、Whisper ONNX 语音转录、版面与表格重建、代码符号提取与嵌入检索。可用作库、CLI、REST API 或 MCP 服务器，Docker/Helm 部署，CPU 默认运行。部分能力（URL 抓取、转录等）需启用 Cargo feature。前身为 Kreuzberg。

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

- 144 种文档格式、175 个扩展名的统一提取，含嵌套压缩包遍历
- 多后端 OCR（Tesseract/PaddleOCR/Candle/VLM）与 Whisper ONNX 语音转录
- 版面与表格结构模型（PP-DocLayout-V3、RT-DETR、TATR、SLANet）重建阅读顺序
- 15 种语言绑定，支持库/CLI/REST API/MCP 服务器/Docker/Helm 多形态运行

## 适用场景

- 批量把 PDF/Office/扫描件转成 Markdown 供下游处理
- 为 RAG 管道做文档解析、代码感知分块与嵌入
- 通过 MCP 服务器让 AI 编码助手直接读取本地文档
- 从音频/视频文件提取语音转录文本

## 场景标签

`文档解析` `OCR` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L89: Point Xberg at anything — a PDF, a scanned image, a spreadsheet, an audio file, a URL, a whole archive, or a source
> L103: Point Xberg at anything — a PDF, a spreadsheet, a scanned image, an audio file, a URL, an archive, a source tree —
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, FLAC, Ogg, WebM, MPEG, MP4, and standard Quick

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9640 --> 9767
    line [9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722, 9721, 9723, 9728, 9734, 9735, 9738, 9741, 9744, 9746, 9754, 9757, 9757]
```

2026-12-03 9,650 → 2027-01-02 9,757（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b828be440c5c` · [字段定义](../../DATASET.md)*
