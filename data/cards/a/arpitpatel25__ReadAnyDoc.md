# arpitpatel25/ReadAnyDoc

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护 · 中文 README

**开源文档解析与智能抽取库，为 LLM 处理 PDF/扫描件**

ReadAnyDoc 用视觉模型逐页读取 PDF、扫描件、照片或 Office 文件，返回带词级引用的块、表格、Markdown 或按用户 schema 抽取的字段；模型外围的引擎补充版面、表单字段、页眉页脚、表格校验与引用。以 Python 库、CLI、兼容 Reducto HTTP API 的服务器及 MCP 服务器形式提供；支持 Claude、OpenAI 或经 Ollama/vLLM 接入的本地视觉模型。README 列明不支持条形码、图表与公式，速度为每页 20-50 秒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析与 schema 抽取的每个值附页面上位置的词级引用
- 兼容 Reducto HTTP API，现有集成改一个 URL 即可接入
- 支持 Claude、OpenAI 及经 Ollama/vLLM 的本地视觉模型
- 提供 LangChain/LlamaIndex 集成与 MCP 服务器

## 适用场景

- 将发票、银行流水、保险理赔单抽取为带引用的 JSON/CSV
- 把 PDF 转成带页码的 Markdown 用于 RAG
- 在本地用自有模型账号替代商业文档解析服务
- 用自有文档和答案键构建解析器评测集

## 场景标签

`文档解析` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L26: form fields, headers and footers, table checks, word-level citations. It runs as a Python library or as a server

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 10 --> 27
    line [11, 12, 13, 26, 26]
```

2026-11-21 11 → 2026-12-20 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f1e0d095053` · [字段定义](../../DATASET.md)*
