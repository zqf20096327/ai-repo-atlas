# wzxsdf/DeepRAG

⭐ 102 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/wzxsdf/DeepRAG) · 个人维护 · 中文 README

**面向企业与开发者的 CRAG 检索增强问答系统**

基于 LangGraph 1.x 状态机实现 CRAG（Corrective RAG）流程：检索→证据评估→生成→校验，证据不足时改写查询重检索，答案缺陷时带反馈重生成。检索采用 BGE-M3 dense 与 Qdrant 原生 BM25 加权 RRF 混合召回，BGE-Reranker-v2-M3 Cross-Encoder 精排；自带 golden 消融基线、异模型 judge 评分、不可答负样本诚实降级率与断点续跑评测执行器。提供 JWT 鉴权与知识库隔离、FastAPI+SSE 流式接口及 MCP Server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CRAG 自纠状态机：改写重检索、反馈重生成、rerank 分数阈值拒答校准
- 混合检索消融：BGE-M3 dense + BM25 sparse（RRF）+ Cross-Encoder 精排，权重扫参结论入档
- 评测基建：62问×48文档 golden 基线、独立异模型 judge、不可答诚实降级率、断点续跑与坏窗口熔断
- MCP Server 提供 kb_list/kb_search/kb_ask 三工具，可接入 Claude Code / Cursor

## 适用场景

- 搭建企业知识库问答并保留引用溯源
- 学习或二次开发 CRAG / Agentic RAG 架构
- 对检索与生成链路改动做可量化回归评测
- 把私有知识库作为 MCP 工具接入 Claude Code / Cursor

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: DeepRAG 是一个**检索增强生成（RAG / Retrieval-Augmented Generation）**问答系统的完整工程实现，核心是 **CRAG（Corrective RAG，纠正式检索增强生成）**状态机：检索
> L22: 区别于大多数 RAG demo 项目，DeepRAG 把**评测当作一等公民**：自带 golden 消融基线、独立异模型 judge 评分、不可答负样本诚实降级率、分块断点续跑的评测执行器——每次改动检索/生成链路都能量化"变好
> L24: > 适合场景：企业知识库问答、RAG 架构学习/二次开发、需要**可量化、可回归**的检索增强系统工程实践。

## 星数曲线

```mermaid
xychart-beta
    title "wzxsdf/DeepRAG 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 9 --> 110
    line [17, 29, 32, 38, 42, 44, 57, 100, 102]
```

2026-11-28 17 → 2026-12-07 102（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0d778f10e97a` · [字段定义](../../DATASET.md)*
