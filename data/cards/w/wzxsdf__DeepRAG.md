# wzxsdf/DeepRAG

⭐ 108 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/wzxsdf/DeepRAG) · 个人维护 · 中文 README

**基于 LangGraph 的 CRAG 检索问答系统：检索自纠闭环与可回归评测**

以 LangGraph 状态机实现 CRAG（Corrective RAG）的检索增强生成问答工程：检索→证据评估→生成→校验，证据不足改写查询重检索、答案缺陷带反馈重生成，并通过 rerank 分数阈值短路拒答。检索为 BGE-M3 dense + Qdrant 原生 BM25 加权 RRF 融合，再接 Cross-Encoder 精排。将评测作为一等公民：自带 golden 消融基线、独立异模型 judge 三维评分、不可答负样本诚实降级率与分块断点续跑评测器。提供 FastAPI+SSE 服务、Web 界面、MCP Server 接入（kb_list/kb_search/kb_ask 三工具）与 deeprag CLI。依赖 MySQL/Qdrant/Redis，README 明确面向企业知识库问答与 RAG 架构学习/二次开发。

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

- CRAG 自纠状态机：证据缺口改写重检索、答案缺陷反馈重生成、阈值拒答校准
- 混合检索：BGE-M3 dense + Qdrant 原生 BM25 加权 RRF + BGE-Reranker-v2-M3 精排
- 评测基线：独立异模型 judge、不可答负样本诚实降级率、断点续跑评测执行器
- MCP Server 三工具供 Claude Code / Cursor 作为知识后端接入

## 适用场景

- 搭建企业知识库问答并要求引用可溯源
- 对 RAG 检索/生成链路改动做消融与回归评测
- 学习 CRAG 状态机架构并二次开发
- 把自有知识库作为 MCP 后端接入编码助手

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: DeepRAG 是一个**检索增强生成（RAG / Retrieval-Augmented Generation）**问答系统的完整工程实现，核心是 **CRAG（Corrective RAG，纠正式检索增强生成）**状态机：检索
> L22: 区别于大多数 RAG demo 项目，DeepRAG 把**评测当作一等公民**：自带 golden 消融基线、独立异模型 judge 评分、不可答负样本诚实降级率、分块断点续跑的评测执行器——每次改动检索/生成链路都能量化"变好
> L28: DeepRAG is a production-style **Agentic RAG** system implementing **CRAG (Corrective Retrieval-Augmented Generation

## 星数曲线

```mermaid
xychart-beta
    title "wzxsdf/DeepRAG 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 8 --> 117
    line [17, 29, 32, 38, 42, 44, 57, 100, 102, 105, 106, 108, 108]
```

2026-11-28 17 → 2026-12-17 108（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1ad91ba85f99` · [字段定义](../../DATASET.md)*
