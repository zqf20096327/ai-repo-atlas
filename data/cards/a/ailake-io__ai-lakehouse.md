# ailake-io/ai-lakehouse

⭐ 46 · Rust · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/ailake-io/ai-lakehouse) · 个人维护

**面向 AI/数据团队的表数据+向量+HNSW 索引合一的 Iceberg 兼容文件格式**

用 Rust 实现的向量原生 Lakehouse 存储格式：把表格数据、嵌入向量和 HNSW 索引合并进单个 Parquet 扩展文件，通过 Iceberg 规范 v2/v3 提供 ACID 事务、时间旅行与回滚。标准 Parquet 读取器（Spark/Trino/DuckDB 等）无需插件即可读表，向量索引藏在文件 footer 中对普通读取器不可见。运行时动态加载 cuBLAS/hipBLAS，CPU 机器回退 SIMD。提供 Rust crate、Python 包、Airflow provider 与 Spark/Trino/Flink 的 JVM 插件，附 13 个 Docker 演示笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个自包含 .parquet 文件同时承载表格数据、嵌入与 HNSW 索引
- 基于 manifest 中质心/半径的几何剪枝，查询前可跳过 95–99% 的 S3 对象
- 运行时动态加载 cuBLAS/hipBLAS，同一二进制支持 CUDA/ROCm/CPU
- 支持 F16 量化与 IVF-PQ，PQ-only 模式约 5GB 存 1 亿向量

## 适用场景

- 在 S3 上统一存放表格与向量数据，避免维护独立向量库
- 为 RAG 应用组装上下文与混合检索（向量+BM25）
- 用 Spark/Trino 等 SQL 引擎直接查询带向量索引的 Iceberg 表
- 构建带情节记忆的 agent 数据层

## 场景标签

`RAG` `向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: Vector-native Lakehouse format built on Apache Iceberg Spec v2/v3, written in Rust.
> L14: **Single self-contained file**: tabular data, embeddings, and HNSW index live together in one Parquet-extended file
> L28: **Rust core, first-class Python and JVM.** The write/search path is pure Rust (zero GC pauses, no JVM heap pressure

## 星数曲线

```mermaid
xychart-beta
    title "ailake-io/ai-lakehouse 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-12-05"]
    y-axis "stars" 43 --> 47
    line [45, 44, 45, 46, 46]
```

2026-11-02 45 → 2026-12-05 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bfc0c4cc7052` · [字段定义](../../DATASET.md)*
