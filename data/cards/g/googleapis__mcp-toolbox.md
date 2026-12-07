# googleapis/mcp-toolbox

⭐ 17,117 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/googleapis/mcp-toolbox) · [官网](https://mcp-toolbox.dev/documentation/introduction/) · 组织维护

**面向 AI agent 与 IDE 的数据库 MCP 服务器与工具框架**

Google 维护的开源 MCP 服务器，将 AI agent、IDE 与应用直接连接到企业数据库。提供两种用途：预置通用工具（如 list_tables、execute_sql）供 Gemini CLI、Claude Code 等 MCP 客户端即插即用地查询数据、探索 schema；以及通过 tools.yaml 定义结构化查询、语义搜索与 NL2SQL 的自定义工具框架。支持 AlloyDB、BigQuery、PostgreSQL、MongoDB、Redis、Elasticsearch 等多种数据库，内置连接池、IAM 认证与 OpenTelemetry 可观测性。提供 Python/JS/Go/Java SDK，可通过 npx、二进制、Docker、Homebrew 或 Go 源码编译运行。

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

- 预置通用 MCP 工具，配置 mcp.json 即可接入 IDE/CLI
- tools.yaml 定义 sources/tools/toolsets/prompts/resources 的自定义工具框架
- 支持 Google Cloud 与第三方共 20+ 种数据库
- 提供 Python、JS/TS、Go、Java SDK 集成

## 适用场景

- 在 IDE 或 CLI 中用自然语言查询和探索数据库
- 为生产环境 agent 构建带权限控制的自定义数据库工具
- 配合 LangChain/ADK 等框架为 agent 接入数据源

## 场景标签

`Agent 框架` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L18: MCP Toolbox for Databases is an open source Model Context Protocol (MCP) server that connects your AI agents, IDEs,
> L23: 1. **Ready-to-use MCP Server (Build-Time):** Instantly connect Gemini CLI, Google Antigravity, Claude Code, Codex, 
> L24: 2. **Custom Tools Framework (Run-Time):** A robust framework to build specialized, highly secure AI tools for your 

## 星数曲线

```mermaid
xychart-beta
    title "googleapis/mcp-toolbox 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 16677 --> 17157
    line [16717, 16824, 16835, 16838, 16851, 16860, 16872, 16880, 16889, 16896, 16900, 16911, 16920, 16925, 16931, 16945, 16950, 16965, 16976, 16991, 17013, 17023, 17032, 17049, 17063, 17077, 17117]
```

2026-11-07 16,717 → 2026-12-07 17,117（+400）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a652f8a788e5` · [字段定义](../../DATASET.md)*
