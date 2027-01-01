# Reider85/OriaHS

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Reider85/OriaHS) · [官网](https://reider85.github.io/OriaAI/) · 个人维护

**给后端开发者的混合搜索服务：词法+向量双通道检索**

基于 FastAPI 的混合搜索后端，组合两个检索通道：PostgreSQL 16 上的 tsvector/pg_trgm 词法通道与 Qdrant 上的 bge-m3 向量通道，经 RRF/加权融合、bge-reranker-v2-m3 重排与 MMR 多样化产出排序结果。通过事务性 outbox+reconciler 保持双存储同步（SLO ≤5 秒），内置熔断、降级、自适应限流，提供 Prometheus/Grafana/OTel 可观测性与夜间离线评测、A/B 框架。提供 Docker 脚本与 PyPI 包两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PostgreSQL 词法通道 + Qdrant bge-m3 向量通道的 RRF/加权融合
- bge-reranker-v2-m3 交叉编码器重排（top-50，推测式并行）
- 事务性 outbox + reconciler 双写同步，含熔断与降级模式
- 夜间离线评测回归门、A/B 框架与 8 个 Grafana 看板

## 适用场景

- 为业务系统搭建词法+语义的混合检索后端
- 需要双存储同步保障与降级容错的搜索服务部署
- 通过离线评测与 A/B 实验迭代排序策略

## 场景标签

`语义搜索` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L27: **OriaHS** is a hybrid search backend that combines two orthogonal ranking channels:
> L29: - 🔤 **Lexical channel** — PostgreSQL 16 + `pg_trgm` + `tsvector` (BM25-style + trigrams, exact matches, rare terms)
> L30: - 🧠 **Vector channel** — Qdrant 1.x + `bge-m3` (1024-dim, multilingual, kNN over dense vectors, semantic similarity

## 星数曲线

```mermaid
xychart-beta
    title "Reider85/OriaHS 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 18
    line [10, 16, 17, 17]
```

2026-12-23 10 → 2027-01-01 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `86daf6bc940a` · [字段定义](../../DATASET.md)*
