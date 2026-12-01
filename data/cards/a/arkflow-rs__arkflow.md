# arkflow-rs/arkflow

⭐ 1,318 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/arkflow-rs/arkflow) · [官网](https://arkflow-rs.com/) · 组织维护

**给开发者用的 Rust 流处理引擎，集成 LLM/嵌入/向量检索**

基于 Rust 与 Tokio 异步运行时的流处理引擎，支持 Kafka、MQTT、HTTP、文件、SQL 数据库、NATS、Pulsar、Redis 等多种输入输出源，内置 SQL 查询、Python UDF、JSON/Protobuf 编解码、VRL、窗口聚合等处理器。AI 集成方面提供 Embedding、LLM（OpenAI 兼容 API）、Qdrant/Milvus/pgvector 向量检索处理器与向量写入输出。提供 WAL 持久化投递、错误输出死信封装、可选 Hub 控制面，Docker 镜像与源码构建两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入输出覆盖 Kafka/MQTT/HTTP/SQL/NATS/Pulsar/Redis 等 20+ 组件
- LLM 与 Embedding 处理器对接 OpenAI 兼容 API
- 向量检索处理器支持 Qdrant、Milvus、pgvector 三种后端
- WAL 持久化实现 at-least-once 投递，事务性 sink 可选 exactly-once

## 适用场景

- 从 Kafka 读取数据流，调用 LLM 做逐行分析后写回
- 为文本列批量生成嵌入并写入向量数据库
- 物联网场景通过 MQTT/Modbus 采集数据做实时处理
- 用 SQL/Python UDF 做流式数据转换与复杂事件处理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: High performance Rust stream processing engine seamlessly integrates AI capabilities,
> L14: It not only supports multiple input/output sources and processors, but also integrates LLM, embedding, and vector-s
> L28: - **Powerful Processing**: Built-in SQL queries, Python UDFs, JSON processing, Protobuf encoding/decoding, batch pr

## 星数曲线

```mermaid
xychart-beta
    title "arkflow-rs/arkflow 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-01"]
    y-axis "stars" 1313 --> 1320
    line [1315, 1314, 1315, 1316, 1317, 1319, 1318, 1318]
```

2026-10-29 1,315 → 2026-12-01 1,318（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e15d66192f44` · [字段定义](../../DATASET.md)*
