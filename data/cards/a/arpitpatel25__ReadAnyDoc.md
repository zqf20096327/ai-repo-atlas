# arpitpatel25/ReadAnyDoc

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护

**开源文档解析与 IDP 库：为 LLM 提供带引用框的 PDF/扫描件提取**

以视觉模型读取 PDF、扫描件、照片与 Office 文件，输出分块结构、表格、Markdown 或按 pydantic/JSON Schema 定义的类型化字段，每个值附带页面位置的词级引用（bounding box）。默认使用 Claude Haiku，也可换 OpenAI 模型或经 Ollama/vLLM 接本地模型。以 Python 库、CLI、Reducto 兼容 API 服务器与 MCP 服务器形式提供；未提交模型账号时依赖模型调用，条码与图表暂不读取。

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

- 每个提取值附带页面上词级引用框，未按原文返回的是/否答案标记低置信
- 提供 Reducto 兼容 HTTP 服务器，现有 Reducto 集成改一个 URL 即可接入
- 支持任意 pydantic 或 JSON Schema 的类型化字段抽取，含 review 与 alternatives 选项
- 内置 bench 与 evals 子命令，可用自有文档按代码评分对比各解析系统

## 适用场景

- 把发票、银行对账单、理赔表单解析成带引用框的 JSON
- 为 RAG 生成带页码的 Markdown 分块
- 在 Claude Code/Cursor 等助手中通过 MCP 解析本地文件
- 用历史人工录入数据构建评测集，按代码给各解析器打分

## 场景标签

`文档解析` `RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L27: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L31: form fields, headers and footers, table checks, word-level citations. It runs as a Python library or as a server

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10 --> 29
    line [11, 12, 13, 26, 27, 28, 28]
```

2026-11-24 11 → 2026-12-23 28（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0d6cb4bc20e6` · [字段定义](../../DATASET.md)*
