# rush-db/rushdb

⭐ 395 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护

**面向 AI agent 的图/向量/分析数据库，带实时 schema**

一个以 Rust 单二进制发布的数据库引擎，将 JSON、CSV、SQL INSERT、Cypher 等写入转为带类型、有关系的记录，同一批记录支持图查询、向量/全文混合检索和聚合。每次写入更新标签、字段、值的实时目录，agent 查询前先读取真实字段。支持 HTTP、PostgreSQL wire、Bolt、gRPC、MCP 协议接入，提供 Python/TypeScript SDK 与 MCP server。Windows 原生不支持，需 WSL 2 或 Docker；自托管为 Apache-2.0，另有 RushDB Cloud 托管服务提供托管嵌入、自然语言搜索等附加功能。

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

- 同一条记录同时支持图查询、向量/BM25 混合检索与聚合，无需第二个存储
- 每次写入更新标签/字段/类型/值的实时 schema 目录，agent 查询前读取真实字段
- 单二进制提供 HTTP、PostgreSQL wire、Bolt、gRPC 四种监听
- 提供 MCP server（stdio 直连模式）与 LangChain/LlamaIndex、OpenClaw 等集成

## 适用场景

- 为 AI agent 存储按用户/会话划分的记忆并支持带出处的召回
- 将文档、CRM、客服数据汇入同一图构建带引用的 RAG
- agent 读取 schema 后写 SQL/Cypher/聚合做数据分析
- 应用内嵌文本与向量搜索，随写入自动保持最新

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The database for AI
> L23: fields, types and values that exist, so an agent queries real fields. Connect
> L144: - **Agent memory.** Memories are records scoped by user, agent or session and

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 381 --> 396
    line [383, 382, 383, 386, 387, 388, 389, 392, 393, 395, 395]
```

2026-11-27 383 → 2026-12-26 395（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `164bb16d4055` · [字段定义](../../DATASET.md)*
