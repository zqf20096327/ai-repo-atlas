# arpitpatel25/ReadAnyDoc

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护 · 中文 README

**面向 LLM 的开源文档解析与智能文档处理库，附引用标注**

ReadAnyDoc 以视觉模型逐页读取 PDF、扫描件、照片和 Office 文件，返回带词级引用的类型化块、表格、Markdown 或按用户 schema 抽取的字段。模型外围有引擎层，补充块类型与位置、表单字段、页眉页脚、表格校验与引用框。以 Python 库、CLI、Reducto 兼容 HTTP 服务器及 MCP 服务器形式提供；默认用 Claude Haiku，也支持 OpenAI 或经 Ollama/vLLM 的本地模型。引擎模式需在本地 CPU 跑布局与 OCR 模型；速度约 20-50 秒/页。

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

- 每个抽取值附带页面上位置的引用框
- 兼容 Reducto HTTP API，改动 URL 即可接入既有集成
- 支持 Claude/OpenAI/Ollama/vLLM 等多种模型后端
- 以 Python 库、CLI、服务器与 MCP 服务器多种形态提供

## 适用场景

- 把发票、银行对账单、理赔表单抽取为带引用的 JSON
- 为 RAG 流水线生成带页码的文档分块
- 在 Claude Code/Claude Desktop 中以 MCP 解析本地文档
- 以自托管服务器替代 Reducto API 端点

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **Reducto, but open source.** ReadAnyDoc is open-source document parsing for LLMs, a Reducto alternative:
> L35: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L37: models; the benchmark numbers are for the default) and returns typed blocks, tables, Markdown, or the fields of you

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a4590b370d16` · [字段定义](../../DATASET.md)*
