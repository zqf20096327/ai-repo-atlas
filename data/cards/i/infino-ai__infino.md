# infino-ai/infino

⭐ 233 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/infino-ai/infino) · [官网](http://infino.ai) · 组织维护

**嵌入型搜索引擎库：在同一份 Parquet 上做全文/向量/混合/SQL 检索**

以库形式运行的检索引擎，无需守护进程或集群，索引即普通 Parquet 文件，可放在 S3/GCS/Azure 或本地磁盘，DuckDB、pyarrow、DataFusion 可读取同一份文件。提供 bm25_search、vector_search、hybrid_search、token_match、exact_match 等搜索函数，检索结果以 SQL 表形式可过滤、连接、聚合，SQL 执行基于 Apache DataFusion。支持三种向量索引模式（flat_ivf/ivf/hnsw_ivf）在内存与延迟间权衡。README 附带可复现基准命令与数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引为普通 Parquet 文件，DuckDB/pyarrow/DataFusion 可读同一份文件
- 搜索即 SQL 表：结果可过滤、join、聚合，RRF 融合混合排序
- 提供 MCP server（infino-mcp）及面向 coding agent 的 supergrep、hermes-infino 等周边
- 三种向量索引模式可配置，支持 flat_ivf/ivf/hnsw_ivf

## 适用场景

- 为 RAG 应用提供单库内的关键词、语义与混合检索
- 将 agent 的记忆、语料、会话记录存在一张表中并按需召回
- 在对象存储上对超内存规模的数据做全文与 SQL 查询
- 给 MCP 客户端（Claude Code/Cursor/VS Code）接入检索工具

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L44: - **Search is just SQL, and lean.** `bm25_search`, `vector_search` and `hybrid_search` are tables:
> L133: ## Built for agents
> L140: - **infino-mcp**: keyword, semantic, hybrid and SQL

## 星数曲线

```mermaid
xychart-beta
    title "infino-ai/infino 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 150 --> 240
    line [157, 158, 162, 166, 167, 172, 194, 198, 199, 200, 202, 210, 214, 217, 227, 233]
```

2026-11-19 157 → 2026-12-18 233（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `437b25abe6ef` · [字段定义](../../DATASET.md)*
