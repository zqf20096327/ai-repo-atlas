# infino-ai/infino

⭐ 246 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/infino-ai/infino) · [官网](http://infino.ai) · 组织维护

**嵌入式搜索库：在一份 Parquet 数据上做全文/向量/混合/SQL 检索**

以库形式提供的搜索引擎，索引直接存于 Parquet 文件，可放在 S3/GCS/Azure 或本地磁盘，无需守护进程或集群；SQL 运行在 Apache DataFusion 之上，提供 bm25_search、vector_search、hybrid_search（RRF 融合）等 6 个搜索函数，结果可作为表进行过滤、join 与聚合。面向需要在同一份数据上同时做关键词、语义与 SQL 检索的开发者，另提供 MCP server、CLI 等组件供 agent 读取记忆与语料。支持 PyPI/npm/cargo 三种安装方式。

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

- 全文/向量/混合/SQL 检索在单份 Parquet 文件上完成，DuckDB、pyarrow、DataFusion 可读同一文件
- 提供 infino-mcp 组件，为 Claude Code、Cursor、VS Code 等 MCP 客户端提供检索能力
- 无守护进程、无锁服务的嵌入式库形态，支持 s3:// 存储路径
- 提供 flat_ivf/ivf/hnsw_ivf 三种向量索引模式，可在内存与延迟间权衡

## 适用场景

- 为 RAG 应用在同一张表上做关键词、语义与混合检索
- 为 agent 存储和检索记忆、语料与对话记录
- 在对象存储上对超出内存规模的数据执行全文与 SQL 查询

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L135: Agents ask compound questions. With Infino, one SQL tool call answers a question that would
> L140: - **infino-mcp**: keyword, semantic, hybrid and SQL
> L51: - **Nothing to operate.** A library, not a cluster: no daemon, no lock service, and readers never

## 星数曲线

```mermaid
xychart-beta
    title "infino-ai/infino 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 189 --> 251
    line [194, 198, 199, 200, 202, 210, 214, 217, 227, 233, 236, 237, 240, 241, 243, 244, 245, 246, 246]
```

2026-12-03 194 → 2027-01-02 246（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8e582a9c488f` · [字段定义](../../DATASET.md)*
