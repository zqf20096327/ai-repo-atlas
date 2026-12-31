# arpitpatel25/ReadAnyDoc

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护

**开源文档解析库：将 PDF/扫描件转为带引证的 Markdown 与结构化数据**

ReadAnyDoc 用视觉模型逐页读取 PDF、扫描件、照片或 Office 文件，返回类型化块、表格、Markdown 或按用户 schema 提取的字段，多数取值附带页面位置引证（bounding box）。默认调用用户自己的 Claude API key（默认 Claude Haiku 5.5），也可用 OpenAI 或经 Ollama/vLLM 接入的本地视觉模型。以 Python 库、CLI、Reducto 兼容 HTTP 服务器和 MCP 服务器形式提供；引擎模式在本地 CPU 运行布局模型与 OCR（Tesseract 可选）。README 不支持条码与图表读取，速度为每页 20-50 秒。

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

- 解析结果带页面级引证与词级 citation，标注每个取值的出处
- 支持 Reducto 兼容 API 服务器，改动一个 URL 即可接入现有集成
- 可按 pydantic 类或 JSON Schema 提取类型化字段，支持 review/alternatives 选项
- 可作 MCP 服务器接入 Claude Code 与 Claude Desktop

## 适用场景

- 把发票、银行对账单、保险理赔单提取为带引证的 JSON/CSV
- 为 RAG 流程将 PDF 转为带页码的文本块
- 用自有 API key 在本地机器上运行文档解析服务
- 替换现有 Reducto 集成的解析后端

## 场景标签

`文档解析` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7: **Reducto, but open source.** ReadAnyDoc is open-source document parsing for LLMs, a Reducto alternative:
> L35: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L39: form fields, headers and footers, table checks, word-level citations. It runs as a Python library or as a server

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 30
    line [11, 12, 13, 26, 27, 28, 29, 29]
```

2026-12-02 11 → 2026-12-31 29（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c3328a943af9` · [字段定义](../../DATASET.md)*
