# arpitpatel25/ReadAnyDoc

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护

**开源文档解析与智能文档处理库：为 LLM 输出带引证的提取结果**

以视觉模型读取 PDF、扫描件、照片与 Office 文件的每一页，输出分块结构、表格、Markdown 或按用户 schema 提取的字段，每个值附带页面上位置级引证。默认模型为 Claude Haiku 5.5，可换用 OpenAI 模型或经 Ollama/vLLM/OpenAI 兼容端点接入本地视觉模型。提供 engine 与 model-only 两种模式，以 Python 库、命令行、MCP server 及 Reducto 兼容 HTTP 服务器形式运行；README 同时给出多组公开基准上的与 Reducto 对比数据。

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

- 每个提取值附带页面上边界框级引证
- 支持 pydantic/JSON Schema 定义字段的结构化提取
- 提供 Reducto 兼容 API 服务器，现有集成改一个 URL 即可
- 提供 MCP server 供 Claude、Cursor 等助手调用

## 适用场景

- 把发票、银行对账单、理赔表单解析为带引证的 JSON
- 为 RAG 流程生成带页码的文档分块
- 用自有文档和答案键构建评测集并评分不同解析器
- 在编码助手中通过 MCP 解析本地文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **Reducto, but open source.** ReadAnyDoc is open-source document parsing for LLMs, a Reducto alternative:
> L22: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L26: form fields, headers and footers, table checks, word-level citations. It runs as a Python library or as a server

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 27
    line [11, 12, 13, 26, 26]
```

2026-11-20 11 → 2026-12-19 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a85e3787ce7` · [字段定义](../../DATASET.md)*
