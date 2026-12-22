# isdaniel/pgtuner_mcp

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/isdaniel/pgtuner_mcp) · 个人维护

**给 MCP 客户端提供 PostgreSQL 性能调优工具的服务器**

一个 Model Context Protocol 服务器，为 Claude Desktop 等 MCP 客户端提供 PostgreSQL 调优工具集：从 pg_stat_statements 提取慢查询、EXPLAIN ANALYZE 执行计划分析、基于负载的索引推荐、借助 HypoPG 做假设索引测试（不占用磁盘），并覆盖数据库健康评分、vacuum 监控、I/O 模式与配置审查。支持 stdio、SSE 与 Streamable HTTP 三种传输模式，HTTP 模式不带认证，网络部署需自建反向代理。需 Python 3.10+ 并要求只读权限的数据库监控账号。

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

- 基于 pg_stat_statements 的慢查询提取与 EXPLAIN ANALYZE 自动问题检测
- AI 索引推荐 + HypoPG 假设索引测试（无需真实建索引）
- 数据库健康评分、vacuum 进度监控、pgstattuple 膨胀检测
- stdio / SSE / Streamable HTTP 三种 MCP 传输模式

## 适用场景

- 用 Claude Desktop 对话式排查 PostgreSQL 慢查询
- 在真实建索引前用假设索引验证执行计划收益
- 定期巡检数据库健康度、锁竞争与 vacuum 状态
- 清理未使用和重复索引并预估索引体积

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: A Model Context Protocol (MCP) server that provides AI-powered PostgreSQL performance tuning capabilities. This ser
> L66: ### Standard Installation (for MCP clients like Claude Desktop)
> L237: ### 1. Standard MCP Mode (Default)

## 星数曲线

```mermaid
xychart-beta
    title "isdaniel/pgtuner_mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-20", "2026-12-22"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-23 31 → 2026-12-22 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6257da30b801` · [字段定义](../../DATASET.md)*
