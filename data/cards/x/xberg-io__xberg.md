# xberg-io/xberg

⭐ 9,631 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/xberg-io/xberg) · [官网](https://docs.xberg.io) · 组织维护

**多语言绑定的文档智能抽取引擎：100+ 格式取文本/表格/元数据**

以 Rust 为核心、提供 15 种语言绑定的文档抽取引擎：从 PDF、Office、图片、音频、URL、压缩包和源码树中读取文本、表格、元数据与结构化数据，支持 OCR、语音转录、代码符号抽取、嵌入与实体/关键词等富化能力，输出 6 种格式。可通过库、CLI（14 个命令）、REST API、MCP server、Docker/Helm 运行，默认 CPU。部分能力（URL 抓取、转录等）需启用 Cargo feature；从源码构建仅启用所选功能。前身为 Kreuzberg。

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

- 107 种文档格式/141 扩展名抽取，含 MIME 智能检测
- OCR 多后端（Tesseract/PaddleOCR/Candle/VLM）与 Whisper ONNX 语音转录
- 支持 Ollama/LM Studio/vLLM 本地或托管 LLM 的 schema 驱动 JSON 抽取
- 提供 REST API、MCP server 与 AI 编码助手插件

## 适用场景

- 把 PDF/扫描件/邮件批量抽取成 Markdown 或 JSON 供下游使用
- 为 RAG 管道做语法感知分块与嵌入
- 通过 MCP server 让 agent 调用文档抽取工具
- 音频/视频文件的语音转文字

## 场景标签

`文档解析` `OCR` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L87: **The fast, precise document-intelligence engine — for every language.**
> L109: |**Audio & video transcription**|Speech-to-text from MP3, M4A, WAV, WebM, and MP4 tracks via Whisper ONNX (tiny → 
> L118: |**Runs anywhere**|Library, CLI (14 commands), REST API (`xberg serve`), MCP server, Docker, Helm — CPU by default

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/xberg 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 9422 --> 9650
    line [9457, 9460, 9468, 9481, 9505, 9441, 9565, 9574, 9578, 9581, 9583, 9586, 9590, 9594, 9597, 9601, 9603, 9604, 9606, 9611, 9614, 9618, 9622, 9625, 9627, 9631, 9631]
```

2026-10-29 9,457 → 2026-12-01 9,631（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `74661972dd1d` · [字段定义](../../DATASET.md)*
