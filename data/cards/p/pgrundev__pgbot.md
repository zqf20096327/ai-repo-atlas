# pgrundev/pgbot

⭐ 1,563 · Go · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/pgrundev/pgbot) · [官网](https://pgbot.dev) · 个人维护

**给开发者和 DBA 的 PostgreSQL 只读健康诊断工具，可为 AI agent 输出结构化结果**

单一静态二进制，以 pg_monitor 只读角色连接 PostgreSQL 14–18，读取数据库自带统计视图，输出按严重度分级的健康报告、未用索引分析、查询洞察，并通过本地基线对比上次运行的差异。所有发现在 Go 中由 SQL 确定性计算；可选 AI 层（ask/explain 命令）仅用自然语言解释这些发现，需一个模型 key。面向 agent 提供 --json 版本化契约（1.6.0）、MCP 服务器与 Claude Code 插件。定位为一次性诊断工具，不做仪表盘与长期监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一静态二进制、只读角色、无需部署 agent 或外部服务
- 本地基线记忆，报告自第三次运行起指出变化及影响
- 确定性发现 + 可选 AI 解释层（AI 不生成发现）
- 版本化 --json 契约、MCP 服务器与 Claude Code 插件

## 适用场景

- 十秒内获得数据库健康诊断而不部署监控平台
- 接手不熟悉的数据库时做只读体检
- 让 AI agent 通过 --json/MCP 获取结构化 Postgres 发现

## 场景标签

 · 领域:数据库运维/可观测性

## 证据(README 行号)

> L58: - **Deterministic** — every finding is computed in Go from SQL; AI only explains.
> L60: - **Built for agents** — versioned `--json`, an MCP server, a skill and a Claude Code plugin.
> L122: Everything else — `inspect`, `queries`, `indexes`, MCP, CI — is fully

## 星数曲线

```mermaid
xychart-beta
    title "pgrundev/pgbot 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1490 --> 1567
    line [1496, 1501, 1504, 1507, 1515, 1516, 1517, 1518, 1521, 1523, 1526, 1528, 1532, 1536, 1540, 1550, 1556, 1560, 1561]
```

2026-11-17 1,496 → 2026-12-16 1,561（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `61ce366adf85` · [字段定义](../../DATASET.md)*
