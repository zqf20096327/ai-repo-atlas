# joranemla/duckdb

⭐ 159 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/joranemla/duckdb) · [官网](https://joranemla.github.io/duckdb/) · 个人维护

**进程内分析型 OLAP 数据库，供应用内嵌入执行 SQL**

DuckDB 是嵌入宿主应用内存运行的列式 OLAP 数据库，不依赖外部服务器守护进程。README 描述其提供向量化查询处理以执行复杂 SQL 聚合，内置零拷贝读取器可从本地或云存储直接扫描 Parquet、CSV 与 Arrow 文件，并提供 Python、R、Rust 的绑定集成。快速开始以 git clone 仓库后通过 python -m duckdb 运行，采用 MIT 许可，可自托管于本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内运行，无外部服务器守护进程
- 零拷贝读取 Parquet、CSV、Arrow 文件（本地或云存储）
- 提供 Python、R、Rust 运行时绑定
- MIT 许可，本机自托管运行

## 适用场景

- 在 Python/R/Rust 应用内嵌执行分析型 SQL
- 直接查询本地或云端 Parquet/CSV/Arrow 大表数据
- 对大型表格数据集执行复杂聚合查询

## 场景标签

 · 领域:数据库/数据分析

## 证据(README 行号)

> L7: **High-performance in-process analytical database**
> L13: Running directly within host application memory rather than an external server daemon, columnar OLAP workloads achi

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/duckdb 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 157 --> 160
    line [158, 159, 159]
```

2026-12-26 158 → 2026-12-29 159（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d6c47d76db08` · [字段定义](../../DATASET.md)*
