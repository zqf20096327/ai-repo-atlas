# memgraph/memgraph

⭐ 4,714 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/memgraph/memgraph) · [官网](https://memgraph.com) · 组织维护

**面向 GraphRAG 与 AI 记忆场景的开源内存图数据库**

Memgraph 是用 C/C++ 构建的内存图数据库，提供兼容 Cypher 的查询语言与 ACID 事务。面向需要实时图分析的场景，README 列出其在 GraphRAG 管道、AI 记忆系统与 agent 工作流中的用途。内置向量、文本与地理空间索引，提供 MAGE 算法库（40+ 图算法）、MCP server、AI Toolkit 集成与 SHOW SCHEMA INFO 模式内省。社区版采用 BSL 许可，另有 Enterprise 版本，可通过 Docker、Helm、各系统包或源码编译安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置向量/文本索引，检索与图遍历在单一查询层完成
- MAGE 算法库含 40+ C++/Python/CUDA 图算法
- 提供 AI Toolkit：agentic 框架集成与 MCP server
- 兼容 Neo4j 的 Cypher 查询语言

## 适用场景

- 为 RAG 应用提供图结构上下文检索
- 给 AI agent 构建持久化记忆存储
- 实时图分析：反欺诈、网络分析、基础设施监控

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L26: Memgraph is a high-performance, in-memory graph database that powers real-time
> L28: for GraphRAG pipelines, AI memory systems, and agentic workflows — delivering
> L39: where performance matters. Memgraph is fully compatible with Neo4j’s Cypher

## 星数曲线

```mermaid
xychart-beta
    title "memgraph/memgraph 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4665 --> 4718
    line [4669, 4671, 4673, 4674, 4677, 4678, 4683, 4684, 4685, 4689, 4690, 4693, 4695, 4697, 4698, 4697, 4698, 4704, 4705, 4709, 4710, 4712, 4713, 4714, 4714]
```

2026-11-25 4,669 → 2026-12-24 4,714（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0a9126a89807` · [字段定义](../../DATASET.md)*
