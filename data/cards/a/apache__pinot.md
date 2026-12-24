# apache/pinot

⭐ 6,189 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/apache/pinot) · [官网](https://pinot.apache.org/) · 组织维护

**面向低延迟 SQL 与向量检索的实时分布式 OLAP 分析数据库**

Apache Pinot 是一个实时分布式 OLAP 数据存储，支持从 Kafka、Pulsar、Kinesis 等流数据源与 HDFS、S3 等批量数据源摄取数据，提供毫秒级低延迟 SQL 查询（内置查询编辑器与 REST API）。支持列式存储、可插拔索引（倒排、StarTree、JSON、地理空间等）、实时 upsert、多租户与 Kubernetes 部署。其向量相似度检索面向语义搜索、推荐与 RAG 场景，README 提到适合面向用户与面向 Agent 的分析应用。使用 Docker 快速启动，生产部署用 Helm chart。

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

- 流批数据源摄入，低延迟 SQL 查询与 REST API
- 支持向量相似度检索，覆盖语义搜索、推荐与 RAG 用例
- 可插拔索引、实时 upsert、内置多租户
- 提供 Helm chart 的 Kubernetes 云原生部署

## 适用场景

- 为用户侧交互式分析产品提供毫秒级实时查询
- 为 AI 助手与 Agent 提供低延迟数据分析后端
- 作为向量数据库支撑语义搜索与 RAG 检索
- 对接 Kafka/Pulsar 流数据做实时聚合分析

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L18: Apache Pinot is a real-time distributed OLAP datastore, built to deliver scalable real-time analytics with low late
> L20: Pinot also supports vector similarity search for vector database use cases such as semantic search, recommendations
> L85: * **Cloud-native on Kubernetes**: Helm chart provides a horizontally scalable and fault-tolerant clustered deployme

## 星数曲线

```mermaid
xychart-beta
    title "apache/pinot 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 6174 --> 6190
    line [6178, 6177, 6176, 6175, 6176, 6177, 6181, 6180, 6181, 6182, 6183, 6184, 6185, 6187, 6189, 6189]
```

2026-11-25 6,178 → 2026-12-24 6,189（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b755b678232f` · [字段定义](../../DATASET.md)*
