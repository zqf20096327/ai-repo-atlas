# arkflow-rs/arkflow

⭐ 1,327 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/arkflow-rs/arkflow) · [官网](https://arkflow-rs.com/) · 组织维护

**Rust 流处理引擎：在数据流转中集成 AI 处理能力**

用 Rust 编写的流处理引擎，通过 YAML 定义输入、处理步骤与输出，支持 Kafka/MQTT/NATS 等消息源、SQL/VRL/Python 处理器、CDC 解码、窗口聚合、死信队列与 WAL。AI 相关能力以处理器形式提供：embedding 计算、LLM 调用及对 Milvus/pgvector/qdrant 等外部向量库的检索。单机以 CLI 运行，多节点场景提供 Hub/Agent 控制平面与 web console，支持配置验证、发布与版本回滚，采用 Apache 2.0 许可并列入 CNCF Landscape。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明式定义流管道，SQL 基于 DataFusion 操作 Apache Arrow 批次
- 处理器含 embedding、llm 调用与 milvus/pgvector/qdrant 向量检索
- Hub/Agent 控制平面与 web console 支持多节点配置发布与回滚
- 提供死信队列、WAL 与 exactly-once 语义说明

## 适用场景

- 从 Kafka 读取订单并用 SQL 过滤重塑后转发到其他主题
- 解码 Debezium CDC 事件并下发到数据库
- 读取 MQTT/Modbus 遥测数据按时间窗口分组
- 在流处理管道中调用 LLM 或查询向量库做数据富化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **ArkFlow is a Rust stream processing engine for routing, filtering, and transforming data in flight.** Define your 
> L74: - **Enrich** (`lookup` / `embedding` / `llm`): Look up values, compute embeddings or call a language model.
> L75: - **Vector search** (`vector_search` / `milvus_search` / `pgvector_search`): Query an external vector store.

## 星数曲线

```mermaid
xychart-beta
    title "arkflow-rs/arkflow 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1316 --> 1328
    line [1318, 1319, 1318, 1317, 1319, 1320, 1322, 1323, 1324, 1325, 1324, 1325, 1327, 1327]
```

2026-12-03 1,318 → 2027-01-01 1,327（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b8e2fd59b2c5` · [字段定义](../../DATASET.md)*
