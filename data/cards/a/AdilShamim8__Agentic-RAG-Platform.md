# AdilShamim8/Agentic-RAG-Platform

⭐ 10 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AdilShamim8/Agentic-RAG-Platform) · [官网](https://adilshamim8.github.io/Agentic-RAG-Platform/) · 个人维护

**面向组织知识管理的可部署 Agentic RAG 平台**

一个以可复现、可评估、可观测为目标的 Agentic RAG 平台，处理持续变化的企业文档。核心机制包括：混合检索（pgvector 密集检索 + Postgres 全文检索，RRF 融合）、BGE 交叉编码器重排、自定义状态机编排（规划、查询分解、多步检索）、带过期与冲突处理的持久记忆、SQL 层 RBAC 预检索过滤、引用校验引擎、基于黄金数据集的 CI 评估门禁，以及 OpenTelemetry + Langfuse 可观测栈。附带 14 天构建教程与面试准备材料。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 密集+词法混合检索，RRF 融合，BGE-reranker-v2-m3 重排
- 自定义状态机 Agent 编排（规划、查询分解、多步检索）
- SQL 层 RBAC 预检索过滤与引用验证引擎
- 黄金数据集评估基线与 CI 质量门禁

## 适用场景

- 搭建对组织内部文档做检索问答的系统
- 需要带引用溯源和权限过滤的企业知识库场景
- 学习带评估与可观测性的 RAG 工程实践

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: # Production-Grade Agentic RAG Platform
> L3: > A reproducible, evaluated, secured, observable, and deployable **Agentic Retrieval-Augmented Generation (RAG)** pl
> L100: |Orchestration|Custom state machine (no LangGraph)|

## 星数曲线

```mermaid
xychart-beta
    title "AdilShamim8/Agentic-RAG-Platform 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6b31d1913524` · [字段定义](../../DATASET.md)*
