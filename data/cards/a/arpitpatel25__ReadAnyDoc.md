# arpitpatel25/ReadAnyDoc

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护 · 中文 README

**开源文档解析与 IDP 库：带引用的 Reducto 替代**

ReadAnyDoc 用视觉模型逐页读取 PDF、扫描件、照片或 Office 文件，返回 Markdown、表格、typed blocks 或按用户 schema 提取的字段，每个值附页面上位置的词级引用。围绕模型的引擎补充版面、表单字段、页眉页脚与表格校验；不打印成单词的是非题标记低置信。以 Python 库、CLI、Reducto 兼容 HTTP 服务器（改动一个 URL 即接入现有 Reducto 集成）及 MCP 服务器形式提供。默认用自有 Claude API key 运行；速度为每页 20-50 秒，且尚不读取条形码与图表。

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

- 每个提取值附页面上 bounding box 的词级引用
- Reducto 兼容 API 服务器，现有集成改一个 URL 即可用
- MCP 服务器接入 Claude Code/Claude Desktop，提供 parse_document 与 extract_fields 工具
- 支持 Claude、OpenAI 或 Ollama/vLLM 本地视觉模型作为解析模型

## 适用场景

- 发票、银行流水、保险理赔表单转 JSON/CSV 并保留引用
- 为 RAG 流水线把 PDF 转成带页码的分块
- 把 LangChain/LlamaIndex 文档加载换成本地解析
- 在 Claude/Cursor 等助手内解析本地文件

## 场景标签

`文档解析` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L35: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L39: form fields, headers and footers, table checks, word-level citations. It runs as a Python library or as a server

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 10 --> 29
    line [11, 12, 13, 26, 27, 28, 28]
```

2026-11-27 11 → 2026-12-26 28（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `01c36b2d260d` · [字段定义](../../DATASET.md)*
