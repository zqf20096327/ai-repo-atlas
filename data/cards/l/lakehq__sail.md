# lakehq/sail

⭐ 3,589 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lakehq/sail) · [官网](https://lakesail.com) · 组织维护

**Rust 编写的 Apache Spark 替代引擎，统一批、流与 AI 负载处理**

Sail 是用 Rust 实现的分布式多模态计算引擎，自称 Apache Spark 的 drop-in 替代品。它兼容 Spark Connect 协议，支持 Spark SQL 与 DataFrame API，无需改写现有 PySpark 代码即可接入。基于 Apache Arrow 与 DataFusion 构建列式向量化执行，无 JVM 依赖。原生支持 Delta Lake、Apache Iceberg 表格式及多种目录服务与存储后端。通过 PyPI 安装，提供 CLI、Python API 与 Kubernetes 集群部署方式；附带 Spark-to-Sail 兼容性扫描工具与实验性 PySpark 函数检查脚本。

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

- 兼容 Spark Connect 协议，支持 Spark SQL 与 DataFrame API，无需代码改写
- 100% Rust 原生实现，基于 Arrow 与 DataFusion 的列式向量化执行
- 原生支持 Delta Lake 与 Apache Iceberg 表格式，集成 AWS Glue、Unity Catalog 等目录服务
- 提供 Spark-to-Sail 扫描器与兼容性检查脚本评估迁移可行性

## 适用场景

- 在不改写 PySpark 代码的前提下迁移到 Rust 引擎运行 SQL/DataFrame 任务
- 在 Kubernetes 集群上部署分布式批处理与流处理
- 运行计算密集型机器学习负载
- 使用 Delta Lake/Iceberg 湖仓格式配合 S3、Azure 等存储后端

## 场景标签

 · 领域:大数据/数据工程

## 证据(README 行号)

> L8: Sail is a **drop-in Apache Spark replacement** written in Rust, unifying batch processing, stream processing, and co
> L10: - **Compatible** with the Spark Connect protocol, supporting Spark SQL and the Spark DataFrame API with no code rew
> L97: Sail provides native support for the Delta Lake and Apache Iceberg table formats.

## 星数曲线

```mermaid
xychart-beta
    title "lakehq/sail 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3501 --> 3597
    line [3509, 3510, 3516, 3521, 3530, 3532, 3533, 3536, 3541, 3544, 3548, 3552, 3556, 3558, 3559, 3564, 3567, 3570, 3572, 3578, 3579, 3583, 3587, 3588, 3589]
```

2026-11-29 3,509 → 2026-12-28 3,589（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `262bc7d96196` · [字段定义](../../DATASET.md)*
