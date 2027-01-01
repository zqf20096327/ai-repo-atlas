# xberg-io/xberg

⭐ 9,757 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**多语言绑定的文档智能抽取引擎：100+ 格式取文本/表格/元数据**

以 Rust 为核心的文档抽取引擎，覆盖 139 种文档格式与 170 个扩展名，提供格式检测、读取、OCR、音视频转录、代码符号抽取与结构化 JSON 抽取，输出文本、Markdown、HTML、JSON 等 6 种格式。通过 FFI 提供 15 种语言绑定，可作为库、CLI、REST API 或 MCP 服务器运行，支持 Docker 与 Helm 部署。OCR 后端可选 Tesseract、PaddleOCR、Candle 或 VLM；部分能力（URL 抓取、转录、重排）需启用 Cargo feature。CPU 默认即可运行。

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

- 139 种格式 / 170 扩展名的统一抽取，含 MIME 检测与嵌套归档递归解包
- OCR 后端可插拔（Tesseract/PaddleOCR/Candle/VLM），支持置信度与语言自动检测
- Whisper ONNX 音视频转录与 schema 驱动的 LLM 结构化抽取（本地或托管模型）
- 15 种语言绑定，可用作库、CLI（14 条命令）、REST API 或 MCP 服务器

## 适用场景

- 为 RAG 管线批量抽取 PDF/Office/网页/源码内容并切块
- 把扫描件与图片经 OCR 转成干净的 Markdown 文本
- 给 Claude Desktop/Cursor 等配置 MCP 服务器做文档抽取
- 部署 REST API 服务统一处理多格式文档入库

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L87: **The fast, precise document-intelligence engine — for every language.**
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, FLAC, Ogg, WebM, MPEG, and MP4 tracks via Whis
> L103: Point Xberg at anything — a PDF, a spreadsheet, a scanned image, an audio file, a URL, an archive, a source tree —

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9625 --> 9769
    line [9637, 9650, 9655, 9657, 9660, 9663, 9670, 9681, 9689, 9692, 9695, 9700, 9701, 9704, 9717, 9722, 9721, 9723, 9728, 9734, 9735, 9738, 9741, 9744, 9746, 9754, 9757]
```

2026-12-02 9,637 → 2027-01-01 9,757（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bad6b76e0b34` · [字段定义](../../DATASET.md)*
