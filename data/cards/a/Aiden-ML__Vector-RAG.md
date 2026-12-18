# Aiden-ML/Vector-RAG

⭐ 11 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Aiden-ML/Vector-RAG) · [官网](https://vector.z-space.online/) · 个人维护 · 中文 README

**面向企业私有化部署的 Agentic RAG 工作台**

Vector RAG 是面向私有化部署的 Agentic RAG 工作台，处理需同时结合实时业务库数据与制度/规范/代码文档的问答场景。机制上：Qdrant 执行稠密向量与 BM25 稀疏向量的混合召回，PostgreSQL 校验用户权限与已发布版本，业务库查询经 AST 级只读 SQL 网关；对话与评测共用执行链路，支持 Trace 下钻、锁定数据集版本的回归评测。默认本地 Qwen3-Reranker-0.6B 精排，可切换云端重排接口。需 Python 3.12 与 Docker Compose v2.24+。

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

- Qdrant 稠密+BM25 稀疏混合召回，PostgreSQL 权限与版本校验
- AST 级只读 SQL 网关联合查询实时业务库与知识库
- Trace 下钻检索命中/工具执行/阶段耗时，锁定数据集版本回归评测
- 支持 MCP 工具、SKILL.md 规程、四档工具权限与人工审批（HITL）

## 适用场景

- 企业制度文档问答并核对原文引用
- 订单等业务数据与审批规则联合查询核验
- 调整模型或检索参数后做逐样本回归对比
- 私有化部署带权限校验的知识库工作台

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Vector RAG 是一个面向私有化部署的 Agentic RAG 工作台，用于处理需要同时结合**实时业务库数据**与**制度、规范、代码等文档**的问答场景。以订单发运核验为例：Agent 先通过只读 SQL 网关查询订单当前
> L7: 线上对话与离线评测共用同一条执行链路。单次回答可在追踪视图中下钻查看检索命中、工具执行与各阶段耗时；切换模型、调整检索参数或修改 Agent 策略后，可锁定数据集版本发起回归实验，逐样本对比输出变化与引用准确率。

## 星数曲线

```mermaid
xychart-beta
    title "Aiden-ML/Vector-RAG 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 12
    line [3, 6, 11]
```

2026-12-16 3 → 2026-12-18 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c162928f99fd` · [字段定义](../../DATASET.md)*
