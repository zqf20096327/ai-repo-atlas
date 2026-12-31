# stackblitz/query-new

⭐ 90 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/stackblitz/query-new) · [官网](https://bolt.new/query) · 组织维护

**自托管分析 agent：用自然语言查询数据仓库并生成图表**

一个可自托管的 Web 分析应用（Next.js 单体，MIT 许可）：连接数据仓库后，agent 读取 schema、生成并执行只读 SQL，以数字、图表、表格和仪表盘回答问题，每个答案附所用查询供核对。支持定时任务经 Slack/邮件上报、多人协作文档、Pyodide 沙箱跑 Python、dbt 模型读取、/mcp 端点的 MCP server 供 Claude 等客户端调用。依赖一个 LLM API key，org pack 机制注入业务指标与术语，内置 eval 套件校验答案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 循环调用工具：列表/描述表、运行 SQL、画图、跑 Python、调 MCP server
- 支持 Snowflake、BigQuery、PostgreSQL、Redshift、Databricks、ClickHouse、MySQL/MariaDB 等仓库适配器
- org pack（org.yaml/semantic.yaml/knowledge.md/evals.yaml）注入业务配置并配 eval 校验
- 仪表盘版本化保存可对比与回滚，Slack/邮件定时报告

## 适用场景

- 用自然语言向数据仓库提问并核对生成的 SQL
- 让 agent 按需求搭建并版本化管理仪表盘
- 在 Slack 中或通过 MCP 客户端发起数据分析
- 定时重跑查询并把结果推送到 Slack 或邮件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Query is an analytics agent. Connect your warehouse and ask a question
> L14: answer shows the query behind it, so you can check it.
> L56: **LLM providers:** Anthropic, Amazon Bedrock, OpenAI and any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "stackblitz/query-new 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 32 --> 95
    line [37, 53, 82, 87, 88, 89, 90, 90]
```

2026-12-17 37 → 2026-12-31 90（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `76b8f29ea074` · [字段定义](../../DATASET.md)*
