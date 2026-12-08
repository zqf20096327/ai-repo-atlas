# Nikhil-creat/OrbitSentry

⭐ 5 · HTML · MIT · 推送 2026-11-03 · [GitHub](https://github.com/Nikhil-creat/OrbitSentry) · [官网](https://orbit-sentry-wheat.vercel.app/) · 个人维护

**航天器遥测异常检测系统：检测、归因、RAG召回与人工审批分诊**

基于 NASA SMAP/MSL 数据的航天器遥测异常检测项目：CNN(3/5/7)+BiLSTM 模型经 EWMA 动态阈值产出异常判定，Integrated Gradients 提供归因，LangGraph 分诊流程结合 Qdrant RAG 事故召回，限流、隔离等高危操作需人工审批。后端为 FastAPI + Docker compose，提供 REST/WS 接口；模型默认未训练，需自行下载 SMAP/MSL 数据训练后才可信，Web demo 为 JavaScript 模拟。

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

- CNN+BiLSTM 异常检测，EWMA 无标签动态阈值
- Integrated Gradients 归因 + Qdrant RAG 事故召回
- LangGraph 分诊 Agent，高危操作需人工审批
- FastAPI + Docker 部署，Vercel 无服务器演示

## 适用场景

- 对 SMAP/MSL 格式遥测通道做异常检测
- 为异常事件生成归因解释与历史事故召回
- 研究带人工审批的 agentic 分诊流程实现

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L2: Spacecraft telemetry anomaly detection (NASA SMAP + MSL), explainable attribution, RAG incident recall and an agenti
> L5: telemetry -> CNN(3/5/7)+BiLSTM(2x80) -> error -> EWMA(30) -> dynamic threshold -> pruning
> L25: - Model ships untrained: download SMAP/MSL data into `data/` and train before trusting scores.

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/OrbitSentry 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-03 4 → 2026-12-08 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f2495a02ef6a` · [字段定义](../../DATASET.md)*
