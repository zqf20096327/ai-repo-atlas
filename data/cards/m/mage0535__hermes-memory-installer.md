# mage0535/hermes-memory-installer

⭐ 211 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mage0535/hermes-memory-installer) · [官网](https://github.com/mage0535/Knowledge-and-Memory-Management) · 个人维护 · 中文 README

**为 AI Agent 提供可安装的外挂长期记忆系统**

Memory Sidecar 是运行在 AI Agent 旁边的外部记忆系统，不修改 Agent 本体：读取 Agent 数据目录、归档会话、构建长期知识，并在后续工作中注入召回上下文。提供 Lite（单文件 SQLite + CJK FTS5，零基础设施）与 Pro（PostgreSQL 16–18 + Hindsight + GBrain + KMM）双模式；通过 stdio/HTTP MCP Server 暴露 recall/remember/entity/forget/health 五个工具，附带安装器、CLI、健康检查、告警与 Grafana/OpenMetrics 可观测组件。面向运行自有 Agent 环境的技术用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式架构：Lite 零基础设施（SQLite+CJK 2-gram FTS5），Pro 集群（PostgreSQL+Hindsight+GBrain）
- 零依赖 JSON-RPC 2.0 stdio MCP Server，暴露 5 个统一记忆工具
- 热/温/冷/策展知识四层召回与跨层 RRF 去重融合
- 内置健康检查、告警队列、指标仪表盘与 OpenMetrics/SLO 汇总

## 适用场景

- 让长期运行的 Agent 跨会话保留和召回上下文
- 为 Claude Code / Cursor / Hermes 等接入统一 MCP 记忆服务
- 搭建带告警与仪表盘的记忆运维监控体系
- 以双语知识笔记参与 Agent 召回检索

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L18: Memory Sidecar is an external memory system that runs next to an AI agent without patching the agent itself. It rea
> L5: - **Pro Mode (Production Cluster):** Seamless scale-out to **PostgreSQL 16–18 + Hindsight 1.4+ + GBrain 0.60+ + KMM*
> L88: `scripts/memory_sidecar_mcp.py` is a zero-dependency JSON-RPC 2.0 stdio MCP server exposing 5 unified tools:

## 星数曲线

```mermaid
xychart-beta
    title "mage0535/hermes-memory-installer 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-26"]
    y-axis "stars" 207 --> 212
    line [208, 209, 210, 211, 211]
```

2026-11-27 208 → 2026-12-26 211（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b71372934814` · [字段定义](../../DATASET.md)*
