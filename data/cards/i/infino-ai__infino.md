# infino-ai/infino

⭐ 245 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/infino-ai/infino) · [官网](http://infino.ai) · 组织维护

**基于 Parquet 的全文/向量/混合/SQL 搜索库，面向 RAG 与 agent**

一个嵌入式搜索库（非集群服务）：将全文 BM25、向量、混合（RRF 融合）与 SQL 查询统一到普通 Parquet 文件之上，索引存于 S3/GCS/Azure 或本地磁盘，SQL 执行基于 Apache DataFusion，并由自建索引加速 WHERE 条件扫描。提供 Python/Rust/Node 三种接口，附带 MCP server 供 Claude Code、Cursor 等 agent 客户端做检索，以及 CLI、图搜索 feature 和可复现基准脚本。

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

- bm25_search/vector_search/hybrid_search 以 SQL 表形式返回，可过滤连接聚合
- 索引为普通 Parquet 文件，DuckDB/pyarrow/DataFusion 可读取同一份数据
- 向量索引三模式 flat_ivf/ivf/hnsw_ivf，支持超出内存的 object storage 服务
- 提供 MCP server、supergrep、hermes-infino 等 agent 集成组件

## 适用场景

- 为 RAG 应用在同一份数据上同时做关键词与语义检索
- 把 agent 的记忆、语料和对话记录存成可检索的表
- 在 S3 上对超过内存规模的数据做全文与 SQL 分析
- 给编码类 agent 提供代码库的排序搜索

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3:  Full-text, vector, hybrid and SQL search over one copy of your data.
> L133: ## Built for agents
> L51: - **Nothing to operate.** A library, not a cluster: no daemon, no lock service, and readers never

## 星数曲线

```mermaid
xychart-beta
    title "infino-ai/infino 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 160 --> 252
    line [167, 172, 194, 198, 199, 200, 202, 210, 214, 217, 227, 233, 236, 237, 240, 241, 243, 244, 245, 245]
```

2026-11-30 167 → 2026-12-29 245（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb1290f26b15` · [字段定义](../../DATASET.md)*
