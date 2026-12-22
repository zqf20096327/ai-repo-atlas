# alankudakkad17/AutoRAG

⭐ 18 · Python · 推送 2026-06-04 · [GitHub](https://github.com/alankudakkad17/AutoRAG) · 个人维护

**汽车行业文档的图+向量混合 RAG 问答系统**

面向汽车行业文档的检索增强生成系统，结合 Neo4j 图数据库与 ChromaDB 向量库，由 LangGraph 编排 10 节点状态图：查询分类、扩展、按意图路由到 GRAPH/VECTOR/HYBRID 管线、交叉编码器重排、相关性门控（低于 0.3 拒答）、数值接地校验。全部模型本地运行（Ollama LLM、本地 embedding 与 reranker），数据不出机器。提供 FastAPI 后端（含 SSE 流式接口）、Gradio 前端与基于 RAGAS 的离线评估脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 10 节点状态机，按查询意图动态路由图/向量/混合检索
- 相关性门控：reranker 分数低于 0.3 时直接拒答
- RAGAS 离线评估，评分用本地 Ollama 判定，无云调用
- 100% 本地模型，无数据外发

## 适用场景

- 对汽车维修手册、规格文档做本地化问答
- 企业内网环境部署无需外部 API 的 RAG 系统
- 检索管线质量离线评估（忠实度/精确率/召回率）

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: > **Graph-enhanced Retrieval-Augmented Generation** for the automotive industry
> L171: |6|`check_relevance`|**Relevance gate** — blocks generation if docs not relevant|
> L291: All scoring uses **local Ollama** as judge — no OpenAI API, no cloud calls.

## 星数曲线

```mermaid
xychart-beta
    title "alankudakkad17/AutoRAG 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 13 --> 19
    line [14, 18, 18]
```

2026-12-17 14 → 2026-12-22 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3e8c77c36345` · [字段定义](../../DATASET.md)*
