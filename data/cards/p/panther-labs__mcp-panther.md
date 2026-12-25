# panther-labs/mcp-panther

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/panther-labs/mcp-panther) · [官网](https://www.panther.com) · 组织维护

**Panther 安全平台的 MCP 服务器：让 AI agent 写检测、查日志、处置告警**

Panther 官方提供的 Model Context Protocol 服务器，将 Panther 安全运营平台能力暴露为约 30 个 MCP 工具，覆盖告警处置（评论、批量更新、AI triage 分析）、数据湖 SQL 查询、定时查询、日志源、检测规则与策略管理、全局辅助函数、数据模型、Schema、指标和用户权限管理。需要 Panther API token 与实例 URL。安装方式为预构建 Docker 镜像或 PyPI（uvx），支持 STDIO 与 Streamable HTTP 两种传输协议，并提供 Cursor、Claude Code、Claude Desktop、Goose 等 MCP 客户端的配置说明。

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

- 提供约 30 个 MCP 工具，覆盖告警、数据湖查询、检测规则、用户权限管理等
- AI 告警分诊工具生成分析与建议并支持事后取回摘要
- 支持 STDIO 与 Streamable HTTP 两种传输协议
- 数据湖查询按实例方言适配 Snowflake 或 Databricks

## 适用场景

- 在 IDE 中用 AI agent 编写和调优安全检测规则
- 用自然语言查询安全日志并分析告警模式
- 批量分诊、评论和解决 Panther 安全告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Panther's Model Context Protocol (MCP) server provides functionality to:
> L261: The MCP Panther server supports multiple transport protocols:

## 星数曲线

```mermaid
xychart-beta
    title "panther-labs/mcp-panther 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-26 50 → 2026-12-25 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4a38b8e50c34` · [字段定义](../../DATASET.md)*
