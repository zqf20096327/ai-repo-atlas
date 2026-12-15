# oracle-samples/oracle-aidp-samples

⭐ 66 · Python · UPL-1.0 · 推送 2026-12-13 · [GitHub](https://github.com/oracle-samples/oracle-aidp-samples) · [官网](https://docs.oracle.com/en/cloud/paas/ai-data-platform/index.html) · 组织维护

**Oracle AI 数据平台 Workbench 的示例笔记本集：示范数据管道、ML 与 AI 集成**

Oracle 维护的示例笔记本集合，演示如何使用 Oracle AI Data Platform (AIDP) Workbench 构建数据管道、运行机器学习负载和集成 AI 能力。内容按入门、私有工作区网络连通性、Delta Lake、迁移、数据摄取（多数据库连接器、Kafka、Excel、多云存储）、血缘追踪、转换模式（Medallion 架构、liquid clustering、Iceberg、SCD、流式处理）等类别组织，并提供 12 个行业变体。笔记本需导入 AIDP Workbench 环境运行，依赖用户提供资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖入门、连通性、Delta Lake、摄取、血缘、转换等类别的笔记本目录
- 多数据库摄取连接器：Oracle 系、SQL Server、PostgreSQL、BigQuery、Kafka 等，支持 SQL pushdown
- Medallion 架构与 liquid clustering 提供教育、金融、医疗等 12 个行业变体
- 通过 DataLineage API 获取并可视化表级与列级血缘，可输出 OpenLineage 事件

## 适用场景

- 在 AIDP Workbench 上学习构建数据管道和运行 PySpark/SQL 分析
- 从 Oracle 数据库、S3、ADLS、Kafka 等多种来源摄取数据
- 从 Databricks 工作区迁移笔记本与文件到 AIDP
- 排查私有工作区与云存储、数据库之间的网络连通性问题

## 场景标签

 · 领域:数据工程/云平台示例

## 证据(README 行号)

> L3: This repository contains a curated collection of sample notebooks demonstrating how to build data pipelines, run mac
> L22: ## Sample Catalog
> L9: Oracle AI Data Platform Workbench is a unified, governed workspace for building, managing, and deploying AI and data

## 星数曲线

```mermaid
xychart-beta
    title "oracle-samples/oracle-aidp-samples 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-22", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 60 --> 67
    line [61, 62, 63, 64, 65, 66, 66]
```

2026-11-16 61 → 2026-12-15 66（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e7ebc79451ce` · [字段定义](../../DATASET.md)*
