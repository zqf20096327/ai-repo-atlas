# NVIDIA/structured-data-models-client

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA/structured-data-models-client) · [官网](https://github.com/NVIDIA/structured-data-models-client) · 组织维护

**调用 NVIDIA 结构化数据基础模型对表格做预测的 Python 客户端**

面向 NVIDIA 结构化数据基础模型的 Python 客户端：用户提供带标注的行与待打分行，模型以 in-context 方式一次给出预测，无需训练循环与超参搜索。客户端负责构建请求、发送到 NIM 推理端点并返回 PredictionResult（可转 pandas DataFrame）。支持单表（kumo-tabular）与多表关系图（kumo-relational）两种模型；提供 in-process 本地运行模式（Python 3.11+，可选 extra）。推理在 NIM 侧运行，本包不下载权重、无需 GPU。含 SQLite/DuckDB/PostgreSQL/Snowflake 等数据源读取器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单表与关系型 schema 两类预测模型，统一调用接口
- 推理运行在 NIM 端点，客户端不下载权重、无需 GPU
- 支持 in-process 本地模型运行（Python 3.11+）
- 内置 SQLite/DuckDB/PostgreSQL/Snowflake/Databricks/S3 数据源读取

## 适用场景

- 对单张标注表格直接提问预测问题
- 对多张关联表的关系型 schema 做跨表预测
- 从数据仓库读取表并生成预测结果

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Ask a predictive question of one table, or of a whole relational schema, and
> L20: Structured-data foundation models predict in context. You give the model
> L25: This client talks to those models. It builds the request, sends it to a NIM

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/structured-data-models-client 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 13 --> 21
    line [14, 16, 17, 18, 20, 20]
```

2026-12-02 14 → 2027-01-01 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `27336c83867b` · [字段定义](../../DATASET.md)*
