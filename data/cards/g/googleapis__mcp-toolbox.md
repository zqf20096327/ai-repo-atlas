# googleapis/mcp-toolbox

⭐ 17,266 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/googleapis/mcp-toolbox) · [官网](https://mcp-toolbox.dev/documentation/introduction/) · 组织维护

**连接 AI agent/IDE 与企业数据库的开源 MCP 服务器**

googleapis 维护的开源 MCP 服务器，将 AI agent、IDE 与应用直接接入企业数据库。提供两种用途：内置通用工具（如 list_tables、execute_sql）让 MCP 客户端即时连接数据库做数据探索与代码生成；以及通过 tools.yaml 配置文件构建自定义工具框架，定义结构化查询、语义搜索与 NL2SQL 能力。内置连接池、IAM 认证与 OpenTelemetry 可观测性，支持 PostgreSQL、MySQL、BigQuery 等多种数据库。可通过二进制、容器镜像、Homebrew、npm 或 Go 源码安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 31,167 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:npm 包 `@google/gemini-cli` 月下载 1,647,448
- 平台:— · 协议:MCP

## 能力要点

- 预置通用工具（list_tables、execute_sql 等）供 MCP 客户端即时使用
- 通过 tools.yaml 定义 sources/tools/toolsets/prompts/resources 的自定义工具框架
- 支持 Google Cloud 与 PostgreSQL、MongoDB、Redis、Elasticsearch 等多种数据库
- 内置连接池、IAM 认证与 OpenTelemetry 端到端可观测性

## 适用场景

- 在 IDE/CLI 中通过自然语言查询和探索数据库
- 为生产环境 agent 构建带安全约束的数据库工具
- 用少于 10 行代码将工具集成进 ADK/LangChain/LlamaIndex agent
- 在 MCP 兼容客户端中配置后即连数据库

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L18: MCP Toolbox for Databases is an open source Model Context Protocol (MCP) server that connects your AI agents, IDEs,
> L24: 2. **Custom Tools Framework (Run-Time):** A robust framework to build specialized, highly secure AI tools for your 

## 星数曲线

```mermaid
xychart-beta
    title "googleapis/mcp-toolbox 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 16853 --> 17291
    line [16889, 16896, 16900, 16911, 16920, 16925, 16931, 16945, 16950, 16965, 16976, 16991, 17013, 17023, 17032, 17049, 17063, 17077, 17117, 17158, 17189, 17199, 17205, 17211, 17233, 17255]
```

2026-11-17 16,889 → 2026-12-16 17,255（+366）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `0f67978e31a6` · [字段定义](../../DATASET.md)*
