# yzsind/wodenbase

⭐ 621 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**MySQL 兼容的 HTAP 数据库，为 AI agent 提供检索**

Rust 编写的 MySQL 协议兼容数据库，定位为 MySQL 的替代升级，应用可迁移而无需改代码。在同一业务数据上支持事务、分析与检索（HTAP），内置向量与属性图存储、GQL 图查询，并通过 AI_GENERATE/AI_EMBED 在 SQL 中调用外部模型服务。提供 MCP Server 与可选 REST SQL API 供 agent 接入。分发包括二进制包、Docker 镜像与源码构建，Linux 源码构建需 Rust 工具链、C/C++ 工具链与 Perl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MySQL 经典协议兼容，支持 ROW/FULL binlog 复制分阶段迁移
- 关键词、向量与图检索可在同一 SQL 查询中组合
- SQL 内置 AI_GENERATE/AI_EMBED 函数，适配 Ollama、vLLM、DashScope 等服务
- 内置属性图存储与 GQL 模式匹配，支持 GraphRAG 场景

## 适用场景

- 在交易库上直接跑分析报表而不另建数仓
- 为 AI agent 提供带向量检索的业务数据存储
- 用 SQL 查询对业务数据做 RAG 与 GraphRAG 检索
- 从 MySQL 无改代码迁移并叠加向量图能力

## 场景标签

`RAG` `向量数据库` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: **A high-performance MySQL-compatible database for HTAP and AI agents**
> L227: write embeddings, store entity relationships, then join retrieval results back
> L233: ### Model calls in SQL: generate text and embeddings

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 238 --> 655
    line [272, 274, 276, 405, 421, 461, 494, 495, 497, 521, 533, 544, 553, 560, 563, 566, 579, 621]
```

2026-12-10 272 → 2026-12-31 621（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `680b253f498d` · [字段定义](../../DATASET.md)*
