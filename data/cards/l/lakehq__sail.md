# lakehq/sail

⭐ 3,541 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/lakehq/sail) · [官网](https://lakesail.com) · 组织维护

**Rust 编写的 Spark 替代引擎：统一批处理、流处理与 AI 工作负载**

以 Rust 实现的分布式多模态计算引擎，兼容 Spark Connect 协议，无需改写代码即可运行 Spark SQL 与 DataFrame API，并提供 Python/Pandas/Arrow UDF 支持。通过 PyPI 包安装，支持本地服务器、CLI 或 Kubernetes 集群部署。原生支持 Delta Lake 与 Apache Iceberg 表格式，集成多个 catalog 提供方与多种存储后端；README 同时给出迁移检查脚本与基准测试结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 Spark Connect 协议，现有 PySpark 代码无需改写
- 基于 Apache Arrow 与 DataFusion 的列式向量化执行
- 原生支持 Delta Lake、Apache Iceberg 表格式与多类 catalog
- 提供 Spark-to-Sail 兼容性扫描脚本辅助迁移

## 适用场景

- 用 PySpark 代码接入 Sail 服务器执行批处理 ETL
- 在 Kubernetes 上以集群模式运行分布式数据处理
- 迁移现有 Spark 工作负载并检查函数兼容性
- 读取写入 S3、HDFS 等多种存储上的湖仓表格式

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: Sail is a **drop-in Apache Spark replacement** written in Rust, unifying batch processing, stream processing, and co
> L10: - **Compatible** with the Spark Connect protocol, supporting the Spark SQL and DataFrame API with no code rewrites 
> L55: **Option 3: Kubernetes.** You can deploy Sail on Kubernetes and run Sail in cluster mode for distributed processing

## 星数曲线

```mermaid
xychart-beta
    title "lakehq/sail 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3487 --> 3540
    line [3491, 3497, 3496, 3497, 3498, 3502, 3504, 3505, 3507, 3506, 3508, 3509, 3510, 3516, 3521, 3530, 3532, 3533, 3536, 3536]
```

2026-11-08 3,491 → 2026-12-08 3,536（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `58cb4ca3f6fb` · [字段定义](../../DATASET.md)*
