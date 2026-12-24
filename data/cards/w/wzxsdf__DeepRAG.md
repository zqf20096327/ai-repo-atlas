# wzxsdf/DeepRAG

⭐ 115 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wzxsdf/DeepRAG) · 个人维护 · 中文 README

**基于 LangGraph 的 CRAG 纠正式 RAG 问答系统**

以 LangGraph 状态机实现 CRAG 闭环：检索→证据评估→生成→校验，证据不足触发查询改写重检索，答案缺陷携带反馈重生成。检索侧采用 BGE-M3 dense 与 Qdrant 原生 BM25 加权 RRF 融合，再经 Cross-Encoder 精排；评测侧提供 golden 消融基线、独立异模型 judge 评分、不可答负样本诚实降级率与断点续跑执行器。部署提供 Docker 全栈一键与宿主机开发两种方式，并内置 MCP Server 供 Claude Code/Cursor 接入。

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

- CRAG 自纠状态机：改写重检索 / 反馈重生成 / rerank 分数阈值拒答
- BGE-M3 + BM25 加权 RRF 混合召回 + Cross-Encoder 精排
- 评测基线：独立异模型 judge、不可答负样本诚实降级率、断点续跑
- MCP Server 提供三工具（kb_list/kb_search/kb_ask）接入编码客户端

## 适用场景

- 搭建企业知识库问答并要求引用可溯源
- 对检索/生成链路改动做消融回归评测
- 作为 CRAG 架构学习与二次开发的工程参考

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: DeepRAG 是一个**检索增强生成（RAG / Retrieval-Augmented Generation）**问答系统的完整工程实现，核心是 **CRAG（Corrective RAG，纠正式检索增强生成）**状态机：检索
> L28: DeepRAG is a production-style **Agentic RAG** system implementing **CRAG (Corrective Retrieval-Augmented Generation
> L33: - **Engineering**: FastAPI + SSE streaming, PyMuPDF parent-child chunking (small-to-big), MySQL/Qdrant/OSS/Redis, i

## 星数曲线

```mermaid
xychart-beta
    title "wzxsdf/DeepRAG 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8 --> 124
    line [17, 29, 32, 38, 42, 44, 57, 100, 102, 105, 106, 108, 109, 110, 113, 115, 115]
```

2026-11-28 17 → 2026-12-24 115（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `185c21cf95f7` · [字段定义](../../DATASET.md)*
