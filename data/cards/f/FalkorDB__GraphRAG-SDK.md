# FalkorDB/GraphRAG-SDK

⭐ 1,048 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/FalkorDB/GraphRAG-SDK) · [官网](https://www.falkordb.com/) · 组织维护

**基于 FalkorDB 的 GraphRAG SDK：开发者构建知识图谱 RAG 应用**

FalkorDB 官方提供的 Python SDK，用于构建基于知识图谱的检索增强生成应用。流程覆盖文档加载、切片、词法图谱构建、实体与关系抽取、去重持久化，以及向量/全文/Cypher 多路检索。答案可附带来源溯源（MENTIONED_IN 边、return_context 上下文返回），应用可校验证据并在证据不足时拒绝作答。需要 Python 3.10+ 与 FalkorDB 服务器 4.20 及以上，通过 pip 安装，可选 pdf extra 支持 PDF 摄取。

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

- 文档到带引用答案的完整 pipeline：load、chunk、抽取、多路检索
- MENTIONED_IN 溯源边将实体提及映射到源 chunk，支持证据校验与拒答
- 增量更新原语 update/delete_document/apply_changes，SHA-256 短路无变更更新
- text-to-Cypher 检索（标注为实验性）与可组合的抽取/检索策略

## 适用场景

- 从企业文档构建可溯源的问答应用，证据不足时拒答
- 在 CI 流程中按 PR 合并批量同步文档到知识图谱
- 为自己的 agent 提供带编号证据的只读图谱检索工具
- 按自定义本体抽取类型化实体与关系构建知识库

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L16: Most GraphRAG systems work in demos and break under production constraints. GraphRAG SDK was built from real deploy
> L14: GraphRAG-SDK pipeline: load, chunk & lexical graph → extract, refine & persist → multi-path retrieval
> L9:  License: Apache 2.0

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/GraphRAG-SDK 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1035 --> 1050
    line [1037, 1036, 1037, 1038, 1039, 1042, 1043, 1044, 1045, 1046, 1047, 1048, 1049, 1049]
```

2026-11-20 1,037 → 2026-12-19 1,049（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `3b8ccd379782` · [字段定义](../../DATASET.md)*
