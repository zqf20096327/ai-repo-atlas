# databendlabs/databend

⭐ 9,543 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/databendlabs/databend) · [官网](https://docs.databend.com) · 组织维护

**面向 AI Agent 与 BI 的云原生数据仓库：分析、检索、AI 一体**

基于 Rust、构建于对象存储之上的开源数据仓库，将 OLAP、全文/向量搜索与增量 ETL 合并到单一无状态计算层，支持 S3/GCS/Azure/OSS/MinIO 与 Parquet/Iceberg 等开放格式。面向需要为 AI Agent 提供数据的工程团队与 BI 用户：提供零拷贝沙箱（CLONE/SWAP/Time Travel）供 Agent 安全试改数据，内置 RBAC、Python UDF 出口规则与审计日志，并提供 MCP Server 与 Agent Skills 接入方式。核心引擎为 Apache 2.0，ee/ 目录下企业模块采用 Elastic 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单引擎覆盖向量化 MPP SQL、BM25 全文检索、HNSW 向量检索与 Geo
- 零拷贝 Agent 沙箱：CREATE TABLE CLONE、SWAP WITH 与 Time Travel
- 内置增量 ETL（Stage/COPY INTO、Stream/Task/Dynamic Table）
- 提供 MCP Server、Agent Skills 与 llms.txt 面向 AI Agent 集成

## 适用场景

- 为 AI Agent 提供可审计、可沙箱测试的统一数据仓库
- 用一套引擎替代独立的 OLAP、搜索与 ETL 集群
- 基于 S3 等对象存储搭建自托管湖仓并对接 dbt/Kafka 等 BI 与数据工具链

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3:  Cloud-Native Analytics & Search Warehouse for AI Agents and BI
> L22: Databend replaces separate OLAP, search, and ETL clusters with a single stateless Rust compute layer over shared ob
> L56: - **AI Agents**: MCP Server & Safe Mode · Agent Skills · Cloud API · External Arrow Flight UDFs · `llms.txt`

## 星数曲线

```mermaid
xychart-beta
    title "databendlabs/databend 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9502 --> 9546
    line [9505, 9508, 9509, 9508, 9507, 9509, 9513, 9514, 9516, 9517, 9519, 9522, 9523, 9525, 9526, 9529, 9530, 9532, 9533, 9537, 9540, 9542, 9543]
```

2026-11-25 9,505 → 2026-12-24 9,543（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4e3a5f44bb60` · [字段定义](../../DATASET.md)*
