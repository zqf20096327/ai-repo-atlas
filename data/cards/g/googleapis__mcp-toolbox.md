# googleapis/mcp-toolbox

⭐ 17,332 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/googleapis/mcp-toolbox) · [官网](https://mcp-toolbox.dev/documentation/introduction/) · 组织维护

**连接 AI 代理/IDE 与企业数据库的开源 MCP 服务器**

googleapis 维护的开源 MCP 服务器，让 AI 代理、IDE 和应用直接连接数据库。提供两种用法：内置通用工具（list_tables、execute_sql 等）供 Gemini CLI、Claude Code 等 MCP 客户端即插即用；以及通过 tools.yaml 定义结构化查询、语义搜索、NL2SQL 的自定义工具框架。内置连接池、IAM 认证与 OpenTelemetry 可观测性。支持 AlloyDB、BigQuery、PostgreSQL、MySQL、MongoDB、Redis、Elasticsearch 等多款数据库。提供 npm/binary/docker/brew/源码多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 31,167 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:npm 包 `@google/gemini-cli` 月下载 1,647,448
- 平台:— · 协议:MCP

## 能力要点

- 预置通用工具（list_tables、execute_sql）可即开即用连接数据库
- tools.yaml 框架定义结构化查询、语义搜索、NL2SQL 工具与 toolsets/prompts/resources
- 内置连接池、IAM 集成认证与 OpenTelemetry 端到端可观测性
- 支持 AlloyDB、BigQuery、PostgreSQL、MongoDB、Redis、Elasticsearch 等数据库

## 适用场景

- 让 IDE/CLI 中的 AI 助手用自然语言查询数据库并发现 schema
- 为生产环境 Agent 构建带受限访问的数据库工具
- 以少于 10 行代码把工具集成进 ADK/LangChain/LlamaIndex 代理

## 场景标签

`Agent 框架` `数据分析` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L18: MCP Toolbox for Databases is an open source Model Context Protocol (MCP) server that connects your AI agents, IDEs,
> L22: It serves a **dual purpose**:
> L41: - **Simplified Development:** Integrate tools into your Agent Development Kit (ADK), LangChain, LlamaIndex, or cust

## 星数曲线

```mermaid
xychart-beta
    title "googleapis/mcp-toolbox 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16891 --> 17372
    line [16931, 16945, 16950, 16965, 16976, 16991, 17013, 17023, 17032, 17049, 17063, 17077, 17117, 17158, 17189, 17199, 17205, 17211, 17233, 17255, 17266, 17284, 17299, 17303, 17312, 17319, 17332]
```

2026-11-24 16,931 → 2026-12-23 17,332（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `445084c61561` · [字段定义](../../DATASET.md)*
