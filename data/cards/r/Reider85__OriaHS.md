# Reider85/OriaHS

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Reider85/OriaHS) · [官网](https://reider85.github.io/OriaAI/) · 个人维护

**开箱即用的 PostgreSQL+Qdrant 混合搜索后端服务**

基于 FastAPI 的混合搜索后端，结合词法通道（PostgreSQL tsvector + pg_trgm）与向量通道（Qdrant + bge-m3 嵌入），通过 RRF/加权融合与 bge-reranker-v2-m3 交叉编码器重排产出排序结果。内置事务性 outbox 同步双写、熔断降级、A/B 框架、夜间离线评测与回归门禁，观测侧提供 Prometheus/Grafana/OpenTelemetry。以 Docker Compose 脚本或 uv 本地运行方式部署，要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 词法+向量双通道检索，RRF/加权融合与交叉编码器重排
- 事务性 outbox + reconciler 保证 Postgres 与 Qdrant 同步，SLO lag ≤5 秒
- 夜间离线评测（Recall@10/nDCG@10/MRR）带回归门禁与 A/B 框架
- Prometheus + Grafana（8 面板）+ OpenTelemetry 全链路观测

## 适用场景

- 为业务系统搭建自托管的词法+向量混合搜索服务
- 需要搜索质量回归评测与 A/B 实验的检索团队
- 多租户场景下带个性化与过滤的文档检索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L27: **OriaHS** is a hybrid search backend that combines two orthogonal ranking channels:
> L30: - 🧠 **Vector channel** — Qdrant 1.x + `bge-m3` (1024-dim, multilingual, kNN over dense vectors, semantic similarity
> L31: - 🔀 **Fusion layer** — RRF, weighted fusion, cross-encoder rerank (`bge-reranker-v2-m3`), MMR diversification.

## 星数曲线

```mermaid
xychart-beta
    title "Reider85/OriaHS 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `af823272c537` · [字段定义](../../DATASET.md)*
