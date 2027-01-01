# awslabs/unified-kg-rag-on-aws

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/awslabs/unified-kg-rag-on-aws) · 组织维护

**在 AWS 上构建知识图谱 RAG 并回答带引用问题的框架**

awslabs 开源的 Python 框架，将多语言文档集摄入为 Amazon Neptune/OpenSearch 上的知识图谱，经 Amazon Bedrock 模型生成带 [n] 来源引用（文档与页码）的回答。同一索引上可选运行 GraphRAG、LightRAG、HippoRAG 2 与可选 RAPTOR 四种方法，检索融合 BM25、向量与图遍历，支持增量索引、种子图合并、MCP 只读服务、本地 Web 控制台与评测（LLM-free 指标加可选 RAGAS）。可无 AWS 账户在本地用 Ollama 快速启动；AWS 部署含 CDK 栈，计费按模型调用与存储小时计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种方法（GraphRAG/LightRAG/HippoRAG 2/RAPTOR）共享同一索引，按问题选择策略
- 混合检索：BM25 + 向量 + 图遍历，RRF 融合与 Bedrock rerank
- [n] 引用标注到文档与 PDF 页码，含溯源轨迹与图谱可视化
- 增量索引与文档状态注册表，只重建新增/变更文档

## 适用场景

- 在自己的 AWS 账户中为多语言文档库搭建图谱 RAG 问答
- 在本地用 Ollama 对比各检索策略的效果与成本
- 通过 MCP 服务器把知识图谱问答暴露给 agent 使用
- 用 run-eval 对不同策略做评测与成本计量

## 场景标签

`RAG` `知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Unified Knowledge Graph RAG on AWS turns a large, multilingual document collection into a knowledge graph on Amazon
> L13: **For** teams who want graph RAG (retrieval-augmented generation over a knowledge graph) in their own AWS account a
> L19: - **Four methods on one index.** GraphRAG (community summaries), LightRAG (dual-level keywords), HippoRAG 2 (Person

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/unified-kg-rag-on-aws 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 41 --> 53
    line [42, 43, 44, 45, 47, 49, 48, 49, 50, 51, 52, 52]
```

2026-12-03 42 → 2027-01-01 52（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `abf26598a58b` · [字段定义](../../DATASET.md)*
