# 686f6c61/radar-huggingface-dataset

⭐ 28 · CC-BY-4.0 · 推送 2026-12-23 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护 · 中文 README

**面向数据分析者的 HuggingFace 模型开源数据集：元数据、许可分类与中文档案**

由 HF//RADAR 自动生成的版本化数据仓库，每日更新三次，覆盖 250,626 个 Hugging Face 模型：规范化元数据、三组分类的许可、每日点赞/下载时间序列、被移除模型（tombstones）与改名记录，并为每个模型生成西班牙语技术档案（92% 有英语翻译）。提供 Parquet 六表、按模型的 JSON/MD 文件、bulk JSONL 与 manifest（含 SHA-256）四种消费方式。限制：档案由语言模型撰写可能含错，指标序列最长 180 天窗口，非全 hub 镜像。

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

- 六张 Parquet 表含 580 万+ 指标点的时间序列
- 保留 21,284 个已从 hub 移除的模型记录及其移除模式
- 每个模型附西班牙语技术档案，字段含 parameters、context_length
- 每日三次增量更新，版本化 release 可复现分析

## 适用场景

- 用 pandas/DuckDB 分析 Hugging Face 模型生态的许可与规模分布
- 追踪某个模型被移除或改名的历史
- 筛选最近 7 天下载增长最多的 GGUF 模型

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L48: La API de Hugging Face responde cómo está un modelo hoy. Este dataset permite
> L196: - **Fichas.** Las redacta un modelo de lenguaje a partir de la model card y

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 29
    line [21, 23, 24, 23, 24, 25, 26, 27, 28, 28]
```

2026-11-25 21 → 2026-12-24 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `16ab61eba855` · [字段定义](../../DATASET.md)*
