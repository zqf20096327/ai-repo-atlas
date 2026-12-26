# 686f6c61/radar-huggingface-dataset

⭐ 28 · CC-BY-4.0 · 推送 2026-12-26 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护 · 中文 README

**HuggingFace 模型开放数据集：元数据、许可分类与下架档案**

由 HF//RADAR 生成的开放版本化数据集，收录 Hugging Face hub 发布的 260,248 个模型：规范化元数据、自有三分类许可标签、每日 likes/下载量时间序列、从 hub 消失的模型墓碑（tombstones）与改名记录，以及每个模型的西班牙语技术卡片（大部分附英文）。每日三次增量更新，提供 Parquet 表、按模型 JSON/MD 文件、bulk JSONL 与 manifest 四种消费方式，配 SCHEMA.md 与 JSON Schema 校验，CI 自动验证。指标序列最长保留 180 天，技术卡片由语言模型生成、README 提示可能含错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六张 Parquet 表：模型元数据、每日指标序列、西/英卡片、墓碑、改名
- 记录 hub 不公告的下架模型及其存续期与下架模式
- license_family 三分类：oss / non-commercial / unknown
- 每日三次增量更新，配 manifest.json 的 SHA-256 校验与固定版本 release

## 适用场景

- 用 pandas/DuckDB 分析 Hugging Face 生态的发布趋势、许可分布与模型规模
- 追踪哪些模型从 hub 消失或改名
- 查阅模型的西班牙语技术卡片了解用途与限制
- 按 license_family 过滤只研究开放许可模型

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L48: La API de Hugging Face responde cómo está un modelo hoy. Este dataset permite
> L196: - **Fichas.** Las redacta un modelo de lenguaje a partir de la model card y

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 22 --> 29
    line [23, 24, 23, 24, 25, 26, 27, 28, 28]
```

2026-11-27 23 → 2026-12-26 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c81b7389e5ca` · [字段定义](../../DATASET.md)*
