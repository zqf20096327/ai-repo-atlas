# awslabs/unified-kg-rag-on-aws

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/awslabs/unified-kg-rag-on-aws) · 组织维护

**在 AWS 账户内部署与评测知识图谱 RAG 的框架**

面向想在自有 AWS 账户中运行图谱 RAG 的团队：把多语言文档集合构建为 Neptune 上的知识图谱与 OpenSearch 索引，通过 Bedrock 回答问题并以 [n] 标注文档与页码出处。同一索引上可按查询选择 GraphRAG、LightRAG、HippoRAG 2 与可选 RAPTOR 四种方法，检索融合 BM25、向量与图遍历；支持增量索引、种子图合并、LLM 免费评测指标与逐查询成本计量。可经 CDK 部署，也可无 AWS 账户在本地以 SQLite+Ollama 运行（约 6 GB 模型下载）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种已发表方法（GraphRAG/LightRAG/HippoRAG 2/RAPTOR）共享一个索引，按查询选择
- BM25+向量+图遍历的混合检索，RRF 融合并经 Bedrock 重排
- 增量索引：仅重建新增与变更文档，删除只移除无他处声明的部分
- 提供只读 MCP server、本地 Web 控制台与 LLM-free 评测指标

## 适用场景

- 在自己的 AWS 账户里搭建带引用溯源的图谱 RAG 问答
- 对多种 RAG 策略做同索引对比评测与成本计量
- 文档持续变更场景下保持索引增量更新
- 把索引作为 MCP 工具暴露给 agent 调用

## 场景标签

`RAG` `知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: **For** teams who want graph RAG (retrieval-augmented generation over a knowledge graph) in their own AWS account a
> L19: - **Four methods on one index.** GraphRAG (community summaries), LightRAG (dual-level keywords), HippoRAG 2 (Person
> L77: |**Local mode** (development, no AWS)|Embedded SQLite graph and vector stores and registry, no server; or Gremlin S

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/unified-kg-rag-on-aws 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 39 --> 51
    line [40, 41, 42, 43, 44, 45, 47, 49, 48, 49, 50, 50]
```

2026-11-27 40 → 2026-12-26 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ef21541be10` · [字段定义](../../DATASET.md)*
