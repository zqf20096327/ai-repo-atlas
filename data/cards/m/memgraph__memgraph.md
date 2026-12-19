# memgraph/memgraph

⭐ 4,710 · C++ · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/memgraph/memgraph) · [官网](https://memgraph.com) · 组织维护

**面向 GraphRAG、AI 记忆与实时图分析的内存图数据库**

Memgraph 是用 C/C++ 构建的内存图数据库，兼容 Neo4j 的 Cypher 查询语言，支持 ACID 事务。它将向量索引、文本索引与图遍历放在同一查询层，用于 GraphRAG 管道、AI 记忆系统和 agent 工作流；附带 MAGE 算法库（40+ 图算法）、MCP server 与 agent 框架集成组件，并支持 Kafka/Pulsar 流式接入、Kubernetes Helm 部署与高可用、多租户等企业功能。社区版采用 BSL 许可，另有企业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置向量/文本/地理空间索引，混合检索可表达为单条 Cypher 查询
- MAGE 算法库含 40+ C++/Python/CUDA 图算法
- 提供 MCP server、AI Toolkit 及 agent 框架集成组件
- 支持 Kafka/Pulsar/RedPanda 流式摄入与 Helm/Kubernetes 部署

## 适用场景

- 为 RAG 系统提供带向量检索的图上下文存储
- 构建需要长期记忆的 agent 应用
- 实时图分析场景如反欺诈与网络监控
- 从 Kafka 流式数据构建实时知识图谱

## 场景标签

`Agent 记忆` `知识图谱` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L26: Memgraph is a high-performance, in-memory graph database that powers real-time
> L28: for GraphRAG pipelines, AI memory systems, and agentic workflows — delivering
> L55: - **AI Toolkit** - Integrations with
> L86: Docker and starts Memgraph with

## 星数曲线

```mermaid
xychart-beta
    title "memgraph/memgraph 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4661 --> 4713
    line [4665, 4667, 4668, 4669, 4671, 4673, 4674, 4677, 4678, 4683, 4684, 4685, 4689, 4690, 4693, 4695, 4697, 4698, 4697, 4698, 4704, 4705, 4709, 4709]
```

2026-11-20 4,665 → 2026-12-19 4,709（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `6447cdb1f4f1` · [字段定义](../../DATASET.md)*
