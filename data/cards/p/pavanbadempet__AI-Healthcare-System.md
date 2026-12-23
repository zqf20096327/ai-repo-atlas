# pavanbadempet/AI-Healthcare-System

⭐ 79 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/pavanbadempet/AI-Healthcare-System) · [官网](https://pavanbadempet.github.io/AI-Healthcare-System/) · 个人维护

**面向医疗数据场景的 Lakehouse 数据平台与临床决策支持门户**

以 Databricks Medallion 架构（Bronze/Silver/Gold）为核心的分布式医疗数据平台：用 PySpark、Delta Lake 4.x 与 Parquet 2.0 处理 EHR、ICU 遥测与流行病学数据，提供 SCD Type 2 历史追踪、Airflow 编排 DAG、基于 pgvector 的多智能体 RAG 与语义缓存。AI 部分包括 TabICLv2 表格基础模型风险评分（含 conformal 区间与 SHAP 归因）、多器官轨迹模拟器，以及 FastAPI + React 临床门户。提供 Docker Compose 与本地 Python 两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Databricks Medallion Lakehouse 三层数据管道与 SCD Type 2 历史维度追踪
- 多智能体 RAG 检索管线，语义缓存与 pgvector HNSW 索引
- TabICLv2 表格基础模型风险评分，含 95% conformal 区间与 C++ SHAP 归因
- Docker Compose 一键启动 FastAPI 后端、React 19 临床 UI 与遥测模拟

## 适用场景

- 搭建医院多源 EHR 与 ICU 遥测的批流一体数据管道
- 为临床风险模型构建 Gold 层特征存储与 OMOP CDM 数据集
- 部署带 RAG 问答的临床决策支持门户
- 按 HIPAA 审计要求实现患者维度的时间点追溯

## 场景标签

`Agent 框架` `多智能体` `RAG` `MLOps` · 领域:Agent 开发

## 证据(README 行号)

> L38: **AI Healthcare Data Lakehouse & Clinical Intelligence Platform** is a distributed data platform and clinical decis
> L44: * **Sub-100ms Multi-Agent RAG**: High-throughput semantic retrieval pipeline integrating distributed embeddings, lo

## 星数曲线

```mermaid
xychart-beta
    title "pavanbadempet/AI-Healthcare-System 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 74 --> 86
    line [75, 77, 81, 82, 84, 85, 79, 80, 79, 78, 79, 79]
```

2026-11-24 75 → 2026-12-23 79（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `4ac6793417de` · [字段定义](../../DATASET.md)*
