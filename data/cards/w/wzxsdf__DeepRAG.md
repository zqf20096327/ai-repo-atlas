# wzxsdf/DeepRAG

⭐ 102 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/wzxsdf/DeepRAG) · 个人维护 · 中文 README

**基于 LangGraph 的 CRAG 纠正式 RAG 问答系统工程实现**

以 LangGraph 1.x 状态机实现的 CRAG 问答系统：检索→证据评估→生成→校验的自纠闭环，证据不足时改写查询重检索，答案缺陷时带反馈重生成。检索采用 BGE-M3 dense 与 Qdrant 原生 BM25 加权 RRF 融合，Cross-Encoder 精排。自带 golden 消融基线、独立异模型 judge 评分、不可答负样本诚实降级率与断点续跑评测执行器。面向企业知识库问答与 RAG 架构二次开发，提供 Docker 全栈部署、JWT 鉴权、用户级知识库隔离与 MCP server 接入。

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

- CRAG 自纠状态机：查询改写重检索 + 反馈重生成 + 阈值拒答校准
- BGE-M3 dense + BM25 sparse 加权 RRF 混合检索与 Cross-Encoder 精排
- 评测基线：消融对照、独立异模型 judge、诚实降级率、分块断点续跑
- MCP server 提供三个工具，可被 Claude Code / Cursor 作为知识后端调用

## 适用场景

- 搭建可量化回归的企业知识库问答系统
- 学习或二次开发 CRAG / Agentic RAG 架构
- 对检索生成链路改动做消融评测对比
- 把知识库检索接入 Claude Code / Cursor 作为 MCP 工具

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: DeepRAG 是一个**检索增强生成（RAG / Retrieval-Augmented Generation）**问答系统的完整工程实现，核心是 **CRAG（Corrective RAG，纠正式检索增强生成）**状态机：检索
> L28: DeepRAG is a production-style **Agentic RAG** system implementing **CRAG (Corrective Retrieval-Augmented Generation
> L32: - **Multi-user KB isolation**: forced JWT auth (fails fast without `JWT_SECRET`), login/register rate limiting, KB 

## 星数曲线

```mermaid
xychart-beta
    title "wzxsdf/DeepRAG 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9 --> 110
    line [17, 29, 32, 38, 42, 44, 57, 100, 102, 102]
```

2026-11-28 17 → 2026-12-08 102（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c926d20f991f` · [字段定义](../../DATASET.md)*
