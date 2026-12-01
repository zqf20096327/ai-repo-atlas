# panther-labs/mcp-panther

⭐ 50 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/panther-labs/mcp-panther) · [官网](https://www.panther.com) · 组织维护

**给 AI agent 提供 Panther 安全平台操作能力的 MCP 服务器**

Panther 的 Model Context Protocol 服务器，向 MCP 客户端暴露约 40 个工具，覆盖告警分诊与状态管理、数据湖 SQL 查询、定时查询、日志源、检测规则（列出/读取/禁用）、全局助手、数据模型、schema、指标与用户权限管理。通过 API token 连接 Panther 实例，支持 STDIO 与 Streamable HTTP 两种传输，提供 Docker 镜像与 PyPI 包（uvx 运行），并给出 Cursor、Claude Code、Claude Desktop、Goose 的客户端配置示例。使用需具备 Panther 实例与 API token；部分数据湖统计功能依赖 Snowflake 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ MCP 工具覆盖告警、数据湖、检测规则、用户权限等 Panther 功能
- 自然语言查询安全日志（Snowflake/Databricks SQL 后端）
- 支持 STDIO 与 Streamable HTTP 传输，可 Docker Compose 部署
- 提供 Cursor / Claude Code / Claude Desktop / Goose 配置示例

## 适用场景

- 在 IDE 中通过 AI agent 编写和调试 Panther 检测规则
- 用自然语言查询安全日志数据湖
- 批量分诊、评论和解决安全告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Panther's Model Context Protocol (MCP) server provides functionality to:
> L137: ## MCP Server Installation

## 星数曲线

```mermaid
xychart-beta
    title "panther-labs/mcp-panther 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-10", "2026-11-22", "2026-12-01"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-10-29 47 → 2026-12-01 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ca5a2e400f61` · [字段定义](../../DATASET.md)*
