# ailake-io/ai-lakehouse

⭐ 46 · Rust · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/ailake-io/ai-lakehouse) · 组织维护

**向量原生 Lakehouse 文件格式：单文件统一表格数据、嵌入与向量检索**

基于 Apache Iceberg 规范 v2/v3 的向量原生 Lakehouse 格式，用 Rust 编写。表格数据、嵌入向量和 HNSW 索引共存于一个 Parquet 扩展文件，向量索引位于文件 footer，标准 Parquet 读取器无需修改即可读取。提供 ACID 事务、时间旅行、几何剪枝（按 centroid 淘汰远处文件）、F16/IVF-PQ 量化降低存储。提供 Rust crate、Python 包、Spark/Trino/Flink JVM 插件、Airflow provider、Docker 演示栈及 Agent 记忆等多模态/混合检索 API。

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

- 单文件内嵌表格数据、嵌入与 HNSW 索引，Iceberg 兼容读取
- 几何剪枝：基于 centroid/radius 在 I/O 前淘汰 95–99% 文件
- 运行时动态加载 cuBLAS/hipBLAS，CPU 回退 AVX-512/AVX2/NEON，无编译期 GPU 依赖
- 提供 Python、Rust、JVM（Spark/Trino/Flink）与 Airflow provider 多端接入

## 适用场景

- 在 S3 上用单一文件统一管理表格数据与向量检索，去掉外部向量库
- 为 RAG 场景组装多模态/混合检索上下文
- 在已有 Iceberg/Spark/Trino 数据栈上增加原生向量搜索能力

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L12: Vector-native Lakehouse format built on Apache Iceberg Spec v2/v3, written in Rust.
> L14: **Single self-contained file**: tabular data, embeddings, and HNSW index live together in one Parquet-extended file
> L26: **One binary, zero GPU build flags.** NVIDIA cuBLAS and AMD hipBLAS are loaded at runtime via `libloading` (dynamic

## 星数曲线

```mermaid
xychart-beta
    title "ailake-io/ai-lakehouse 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-18", "2026-12-09"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-10 45 → 2026-12-09 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `168c0cff52a6` · [字段定义](../../DATASET.md)*
