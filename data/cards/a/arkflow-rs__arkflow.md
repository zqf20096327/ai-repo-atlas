# arkflow-rs/arkflow

⭐ 1,318 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/arkflow-rs/arkflow) · [官网](https://arkflow-rs.com/) · 组织维护

**Rust 流处理引擎，集成 LLM/嵌入/向量检索做实时分析**

基于 Rust 与 Tokio 异步运行时的流处理引擎：支持 Kafka、MQTT、HTTP、SQL 数据库、NATS、Redis 等多种输入输出源，内置 SQL 查询、Python UDF、JSON/Protobuf 编解码、VRL 处理与窗口缓冲。AI 集成以处理器形式提供：通过 OpenAI 兼容 API 做批量嵌入与逐行补全，支持查询 Qdrant/Milvus/pgvector 做向量检索。可选 Hub 控制面与 Web 控制台管理多节点。提供 Docker 镜像与源码构建两种安装方式，WAL 持久化支持 at-least-once 投递。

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

- OpenAI 兼容 API 的嵌入与 LLM 补全处理器，带并发上限
- 向量检索支持 Qdrant、Milvus、pgvector 三种后端，输出端可写入向量库
- 多窗口缓冲（会话/滚动）与 WAL 持久化投递
- 多种输入输出源（Kafka/MQTT/HTTP/Iceberg/InfluxDB 等）

## 适用场景

- 从 Kafka 读取数据流，经 LLM 处理后写回下游系统
- 实时数据流做向量化并写入 Qdrant/Milvus 供检索
- IoT 场景（MQTT/Modbus）数据流的 SQL 与窗口处理

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L14: It not only supports multiple input/output sources and processors, but also integrates LLM, embedding, and vector-s
> L129: - **Embedding** (`embedding`): Batch-embed a text column via an OpenAI-compatible API and append vector columns
> L131: - **Vector Search** (`vector_search`): Search a Qdrant collection for top-k nearest neighbors of each row's vector

## 星数曲线

```mermaid
xychart-beta
    title "arkflow-rs/arkflow 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 1313 --> 1320
    line [1315, 1314, 1315, 1316, 1317, 1319, 1318, 1318]
```

2026-10-27 1,315 → 2026-11-29 1,318（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f17d17b1aa93` · [字段定义](../../DATASET.md)*
