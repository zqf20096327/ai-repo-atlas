# arkflow-rs/arkflow

⭐ 1,317 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/arkflow-rs/arkflow) · [官网](https://arkflow-rs.com/) · 组织维护

**Rust 流处理引擎：接入 LLM/向量服务做实时数据管道**

基于 Rust 与 Tokio 异步运行时的流处理引擎，支持 Kafka、MQTT、HTTP、文件、SQL 数据库等多种输入输出源，内置 SQL 查询、Python UDF、JSON/Protobuf 编解码、VRL 等处理器，并提供可选的 WAL 持久化与错误输出/熔断机制。AI 相关部分以处理器组件形式存在：通过 OpenAI 兼容 API 批量生成 embedding 与 chat completions，支持 Qdrant/Milvus/pgvector 的向量检索与写入。以 Docker 镜像（GHCR）与源码构建方式提供，经 YAML 配置运行；已列入 CNCF Cloud Native Landscape。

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

- 多种输入输出源（Kafka/MQTT/HTTP/文件/SQL/NATS 等）与模块化组件设计
- LLM/embedding 处理器经 OpenAI 兼容 API 调用，带并发上限控制
- 支持 Qdrant、Milvus、pgvector 的向量检索与向量写入输出
- 会话/滚动窗口缓冲、错误死信信封与熔断机制

## 适用场景

- 从 Kafka 读取流数据经 SQL/UDF 处理后写回多个目标
- 流式数据经 LLM/embedding 处理后写入向量数据库
- 物联网设备数据经 MQTT/Modbus 接入做实时处理
- 带窗口聚合与错误兜底的流管道运维场景

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L12: High performance Rust stream processing engine seamlessly integrates AI capabilities,
> L129: - **Embedding** (`embedding`): Batch-embed a text column via an OpenAI-compatible API and append vector columns
> L130: - **LLM** (`llm`): Send each row to an OpenAI-compatible chat completions API with bounded concurrency and append 

## 星数曲线

```mermaid
xychart-beta
    title "arkflow-rs/arkflow 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1315 --> 1320
    line [1316, 1317, 1319, 1318, 1319, 1318, 1317, 1317]
```

2026-11-19 1,316 → 2026-12-18 1,317（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `cb961565940b` · [字段定义](../../DATASET.md)*
