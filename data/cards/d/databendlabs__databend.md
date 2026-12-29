# databendlabs/databend

⭐ 9,543 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/databendlabs/databend) · [官网](https://docs.databend.com) · 组织维护

**面向 AI Agent 与 BI 的云原生湖仓，统一分析、搜索与 AI**

基于 Rust 构建的云原生数据仓库，以对象存储（S3/GCS/Azure/OSS/MinIO）为共享存储，用单一无状态计算层替代独立的 OLAP、搜索与 ETL 集群。提供向量化 MPP SQL、BM25 全文检索、HNSW 向量搜索、VARIANT JSON 与 Geo；内置增量 ETL（Stream/Task/Dynamic Table）；为 AI Agent 提供零拷贝沙箱（CREATE TABLE CLONE、SWAP WITH、Time Travel）、RBAC 与 SQL 审计日志。可通过 Docker 自托管，或使用 Databend Cloud 无服务版。核心引擎 Apache 2.0，企业模块 Elastic 2.0。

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

- 单引擎覆盖 SQL 分析、BM25 全文与 HNSW 向量混合搜索
- 零拷贝 Agent 沙箱：CLONE/原子 SWAP/Time Travel，供 Agent 安全试改数据
- 内置增量 ETL（Stage+COPY、Stream+Task+Dynamic Table），无需外部编排器
- 提供 MCP Server、Agent Skills 与 llms.txt 等 AI Agent 集成入口

## 适用场景

- 为 AI Agent 存储与分析轨迹数据（日均 100 亿+事件、模型评估）
- 基于 Parquet 与 Iceberg 构建多 PB 级湖仓数据仓库
- 统一承载日志与可观测性数据的 SQL 及全文检索分析
- 实时分析场景下用 Stream+Task 摄取与加工流式数据

## 场景标签

`向量数据库` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Cloud-Native Analytics & Search Warehouse for AI Agents and BI
> L29: |**Zero-Copy Agent Sandboxes**|Instant `CREATE TABLE ... CLONE`, atomic `SWAP WITH` promotion, and Time Travel (`AT
> L70: - **AI Agents**: MCP Server & Safe Mode · Agent Skills · Cloud API · External Arrow Flight UDFs · `llms.txt`

## 星数曲线

```mermaid
xychart-beta
    title "databendlabs/databend 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9504 --> 9546
    line [9507, 9509, 9513, 9514, 9516, 9517, 9519, 9522, 9523, 9525, 9526, 9529, 9530, 9532, 9533, 9537, 9540, 9542, 9543, 9542, 9543, 9541, 9543, 9543]
```

2026-11-30 9,507 → 2026-12-29 9,543（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `66b2f42907d5` · [字段定义](../../DATASET.md)*
