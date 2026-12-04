# Sega757/Fast-AtomRAG-Core

⭐ 85 · Python · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/Sega757/Fast-AtomRAG-Core) · 个人维护

**为 RAG 提供低延迟混合检索服务：向量+图检索+路由**

面向 AtomRAG 场景的检索服务：知识原子经 Atom-Entity Graph 组织，检索时并行执行向量通道与本地 Personalized PageRank 图通道，经 RRF 融合排序输出；自校准路由按各模式滚动 p95 延迟与端到端 SLA 过滤检索模式。服务本身不生成答案，仅返回上下文原子与路由决策，LLM 生成器由下游接入。词形还原（Snowball/Porter）与字符三元组兜底用于实体匹配；SQLite WAL 为持久化事实来源。提供 Docker 与 Python 3.12 两种部署方式，附带 Prometheus 指标与 Swagger UI。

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

- 向量 + 图（PPR）双通道检索，RRF 融合排序
- 基于滚动 p95 延迟的自校准 SLA 路由（CA-RAG）
- SQLite WAL 崩溃安全持久化，内存仅在提交后变更
- 最小依赖栈：FastAPI/uvicorn/pydantic/numpy，无向量数据库与 NLP 库

## 适用场景

- 为 RAG 系统提供多跳检索上下文
- 接入自有 LLM 生成器构建问答管线
- 在低延迟 SLA 约束下动态选择检索模式
- 用基准脚本评测多跳检索召回率

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Low-latency **vector + graph retrieval** service for AtomRAG: knowledge atoms linked through an Atom-Entity Graph (A
> L9: The service does **not** generate answers. It returns context (atoms) plus a routing decision; plug in any LLM gener

## 星数曲线

```mermaid
xychart-beta
    title "Sega757/Fast-AtomRAG-Core 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-12-04"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-11-01 84 → 2026-12-04 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `06dcbe8f7c4a` · [字段定义](../../DATASET.md)*
