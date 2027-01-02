# 686f6c61/radar-huggingface-dataset

⭐ 29 · CC-BY-4.0 · 推送 2026-12-31 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**面向分析者的 HuggingFace 模型开放数据集：元数据、许可、指标与下架记录**

由 HF//RADAR 生成的开源版本化数据集，收录 HuggingFace hub 上 28 万余模型的规范化元数据、三类许可分类、每日 likes/下载时序、被移除模型（tombstones）与改名记录，并为每个模型生成西班牙语技术档案（92% 有英文版）。每日更新三次，以 Parquet 表、逐模型 JSON/Markdown、bulk JSONL 与 manifest 四种形式发布，配套 SCHEMA.md、JSON Schema 与 CI 校验。涵盖许可分析、趋势追踪、下架模式研究等用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 280,130 个模型的 Parquet 六表结构（含 metrics 时序 695 万点）
- 保留 23,960 个已下架模型的记录及其下架模式
- 每个模型带西语技术档案，英文版覆盖 92%
- manifest 提供 SHA-256 校验，CI 每次推送验证数据一致性

## 适用场景

- 用 pandas/DuckDB 分析 HuggingFace 生态的许可与格式分布
- 追踪模型 likes/下载量的逐日变化趋势
- 研究 hub 上模型下架与改名现象
- 按 license_family 过滤开源许可模型做选型调研

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L48: La API de Hugging Face responde cómo está un modelo hoy. Este dataset permite
> L76: |Tabla|Filas|Qué es|

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 22 --> 30
    line [23, 24, 23, 24, 25, 26, 27, 28, 29, 29]
```

2026-12-04 23 → 2027-01-02 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b74dbcb8f63c` · [字段定义](../../DATASET.md)*
