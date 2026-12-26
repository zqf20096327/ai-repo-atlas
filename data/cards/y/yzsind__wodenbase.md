# yzsind/wodenbase

⭐ 560 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**面向 HTAP 与 AI agent 的 MySQL 兼容数据库**

以 Rust 编写的 MySQL 兼容数据库：通过 MySQL classic 协议支持事务与分析混合负载（HTAP），同一份数据上提供原生向量检索、属性图（GQL）检索与图遍历。面向 AI agent 场景提供 SQL 内模型调用函数（AI_GENERATE/AI_EMBED）与 MCP Server、REST SQL 接口，支持 RAG、GraphRAG 与持久化 agent 记忆。安装途径包括预编译二进制包、源码构建、systemd/Windows 服务安装器与 Docker 镜像。数据库自行声明目标是替代升级 MySQL，多数应用可免改代码迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MySQL classic 协议兼容，附带 RETURNING、序列、部分索引等 PostgreSQL 风格特性
- SQL 内置 AI_GENERATE 文本生成与 AI_EMBED 向量嵌入函数
- 原生向量存储与属性图（GQL）检索，支持 RAG/GraphRAG 混合查询
- 可选 MCP Server 与 REST SQL API（NDJSON 流式）

## 适用场景

- 在同一业务库上同时跑事务、分析与向量检索
- 为 AI agent 提供带 MCP 接入的持久记忆与知识库
- 从 MySQL 分阶段迁移并叠加向量/图检索能力

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A high-performance MySQL-compatible database for HTAP and AI agents**
> L7: Run transactions, analytics and AI retrieval on the same business data.
> L229: property graph storage and retrieval, and SQL access to external models for
> L230: retrieval-augmented generation (RAG), GraphRAG, knowledge bases, and persistent

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 244 --> 588
    line [272, 274, 276, 405, 421, 461, 494, 495, 497, 521, 533, 544, 553, 560]
```

2026-12-10 272 → 2026-12-26 560（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c66c76bb05eb` · [字段定义](../../DATASET.md)*
