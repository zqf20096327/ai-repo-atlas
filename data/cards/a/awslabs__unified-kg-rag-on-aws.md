# awslabs/unified-kg-rag-on-aws

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/awslabs/unified-kg-rag-on-aws) · 组织维护

**给团队的 AWS 知识图谱 RAG 框架：一个索引跑四种方法**

把多语言文档集转为 Amazon Neptune/OpenSearch 上的知识图谱，经 Amazon Bedrock 回答问题并以 [n] 标注来源文档与页码。在共享索引上运行 GraphRAG、LightRAG、HippoRAG 2 和可选 RAPTOR，可按查询选择策略；检索融合 BM25、向量与图遍历（RRF 融合加 rerank）。支持增量索引、种子图谱合并、无 LLM 的评测指标、只读 MCP server 与本地 web console；可完全本地运行（SQLite + Ollama），或经 CDK 部署整套 AWS 栈。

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

- 四种 RAG 方法共享同一索引与 13 阶段摄取管线，按查询选择策略
- 混合检索：BM25 + 向量 + Neptune 图遍历，RRF 融合加 rerank
- 增量索引：仅重建新增与变更文档，删除只移除无他文档陈述的内容
- 只读 MCP server 与本地 web console，答案带文档页码级引用

## 适用场景

- 在自己的 AWS 账号内部署图 RAG 并按文档变化保持索引最新
- 对比多种 RAG 策略的回答质量与成本后再选型
- 多语言文档库的问答并要求答案可溯源到原始 PDF 页码

## 场景标签

`RAG` `知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Unified Knowledge Graph RAG on AWS turns a large, multilingual document collection into a knowledge graph on Amazon
> L19: - **Four methods on one index.** GraphRAG (community summaries), LightRAG (dual-level keywords), HippoRAG 2 (Person
> L85: Architecture at a glance: documents and seed graphs go through the 13-stage ingestion into Neptune, OpenSearch and 

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/unified-kg-rag-on-aws 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 38 --> 50
    line [39, 40, 41, 42, 43, 44, 45, 47, 49, 48, 48]
```

2026-11-20 39 → 2026-12-19 48（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7c05f675fab7` · [字段定义](../../DATASET.md)*
