# Zipstack/unstract

⭐ 7,506 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/Zipstack/unstract) · [官网](https://unstract.com) · 组织维护

**用 LLM 把非结构化文档抽取为 JSON 的平台，供 API 与 ETL 使用**

Unstract Document Studio 是一个文档数据抽取平台：用户用自然语言 prompt 定义抽取 schema，对 PDF、图片、扫描件等多类文件生成结构化 JSON，可部署为 REST API 或 ETL 管道。内置 Prompt Studio 定义 schema、文件连接器（S3/GCS/SFTP 等）与数仓目标（Snowflake/Redshift/BigQuery 等），并提供 MCP Server 与 n8n 节点接入。需 Docker Compose 与 8 GB 内存本地运行；LLMChallenge 双 LLM 校验、Human-in-the-Loop 审阅等为企业云版功能；采用 AGPL-3.0 许可，默认集成 Posthog 可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言 prompt 定义抽取 schema（Prompt Studio）
- REST API 与 ETL 管道两种交付方式
- 支持 PDF/DOCX/XLSX/PPTX/图片等多类文件格式
- MCP Server 接入 AI agent，提供 n8n 节点

## 适用场景

- 把发票、报表等文档批量抽取为结构化 JSON 入库
- 把文档抽取能力作为 REST API 集成到业务系统
- 从对象存储/SFTP 拉取文档并装载到数据仓库
- 通过 MCP 让 AI agent 调用文档抽取能力

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: Unstract Document Studio uses LLMs to extract structured JSON from documents — PDFs, images, scans, you name it. De
> L37: |LLM integration|Build your own pipeline|Plug in any provider (OpenAI, Anthropic, Bedrock, Ollama)|
> L55: **ETL Pipeline** — Pull documents from a folder, process them, load to your warehouse. Docs →

## 星数曲线

```mermaid
xychart-beta
    title "Zipstack/unstract 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7439 --> 7512
    line [7445, 7448, 7450, 7455, 7457, 7459, 7461, 7463, 7465, 7467, 7474, 7480, 7483, 7485, 7488, 7493, 7494, 7499, 7504, 7506, 7506]
```

2026-11-12 7,445 → 2026-12-11 7,506（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dcab9cdcabf4` · [字段定义](../../DATASET.md)*
