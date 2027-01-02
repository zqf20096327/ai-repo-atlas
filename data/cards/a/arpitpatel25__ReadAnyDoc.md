# arpitpatel25/ReadAnyDoc

⭐ 29 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护

**开源文档解析与提取库：为 LLM 工作流把 PDF/扫描件转为带引证的结构化数据**

用视觉模型逐页读取 PDF、扫描件、照片和 Office 文件，输出类型化块、表格、Markdown 或按自定义 schema 提取的字段，每个值附页面位置引证。默认用 Claude Haiku 并运行在用户自己的 API key 上，也可换 OpenAI 或经 Ollama/vLLM 的本地视觉模型。模型外围的引擎提供布局、表头表尾、表格校验与词级引证；以 Python 库、CLI、MCP 服务器及兼容 Reducto HTTP API 的服务四种形态提供。局限：不读条形码与图表，速度为每页 20-50 秒。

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

- 每个提取值附词级/页面框引证，未按原文呈现的是非答案标记低置信度
- Reducto 兼容 API 服务器，现有集成改一个 URL 即可用
- 支持任意 Claude、OpenAI 或 OpenAI 兼容端点及本地视觉模型
- 以 Python 库、CLI、MCP 服务器、Reducto 兼容服务四种形态提供

## 适用场景

- 把发票、银行流水、理赔表单解析为 JSON 并保留每个值的出处
- 为 RAG 流水线把 PDF 切成带页码的分块
- 接入 Claude Code / Claude Desktop 作为文档解析 MCP 服务器
- 用自建模型账号替代商业解析 API

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **Reducto, but open source.** ReadAnyDoc is open-source document parsing for LLMs, a Reducto alternative:
> L35: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L37: models; the benchmark numbers are for the default) and returns typed blocks, tables, Markdown, or the fields of you

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 30
    line [11, 12, 13, 26, 27, 28, 29, 29]
```

2026-12-04 11 → 2027-01-02 29（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2390c5612f29` · [字段定义](../../DATASET.md)*
