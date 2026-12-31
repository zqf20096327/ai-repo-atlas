# 686f6c61/radar-huggingface-dataset

⭐ 29 · CC-BY-4.0 · 推送 2026-12-30 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**面向数据分析者的 Hugging Face 模型元数据开放数据集**

由 HF//RADAR 生成的版本化开放数据集，收录 Hugging Face hub 上的模型：标准化元数据、许可三分类（oss/non-commercial/unknown）、每日 likes 与下载量时间序列、已下架模型的 tombstone 记录、改名记录，以及每个模型的西班牙语技术卡片（多数附英译）。每日更新三次，提供 Parquet 六表、逐模型 JSON/MD、bulk JSONL 与 manifest（含 SHA-256）四种消费方式。仅覆盖通过趋势/新建/更新列表及近 7 日带许可模型，并非全 hub 镜像。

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

- 264,863 个模型的元数据与许可分类，每日更新三次
- 642 万点指标时间序列：likes、30 天下载量与趋势分
- 22,902 个已下架模型的 tombstone 及下架模式记录
- 西班牙语技术卡片覆盖全部模型，91% 附英文翻译

## 适用场景

- 用 pandas/DuckDB 分析 Hugging Face 生态的发布趋势与许可分布
- 追踪模型下架与改名历史，hub 本身不公布这些信息
- 按 license_family 过滤开源许可模型做选型研究
- 查阅模型的西班牙语技术卡片了解用途与要求

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L48: La API de Hugging Face responde cómo está un modelo hoy. Este dataset permite
> L65: |**Tablas Parquet**|Hugging Face y release `latest`|Análisis con pandas, DuckDB, Polars o `datasets`. Lo recomendad

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 22 --> 30
    line [23, 24, 23, 24, 25, 26, 27, 28, 29, 29]
```

2026-12-02 23 → 2026-12-31 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6d8e4c658e5d` · [字段定义](../../DATASET.md)*
