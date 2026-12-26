# 686f6c61/radar-huggingface-dataset

⭐ 28 · CC-BY-4.0 · 推送 2026-12-25 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**Hugging Face 模型的开源数据集：规范化元数据与西语档案**

由 HF//RADAR 生成的开源版本化数据集，收录 Hugging Face hub 上的模型信息：规范化元数据、三级许可分类（oss/non-commercial/unknown）、每日 likes 与下载序列、被下架模型留档（tombstones）与改名记录，并为每个模型生成西班牙语技术档案（大部分附英文）。以 Parquet 六表、按模型的 JSON/Markdown 文件、bulk JSONL 和 manifest 四种形式发布，每日三次增量更新，通过 CI 校验并按语义化版本发布 release。数据来自 HF API 与模型卡，档案由语言模型撰写，README 提示档案可能含错、需对照原始模型卡。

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

- 257,291 个模型的元数据、许可分类与参数规模，附 21,854 条下架模型留档
- 607 万点的每日 likes/下载时间序列，支持趋势分析
- 每个模型一份西班牙语技术档案（91% 有英文版）
- Parquet/单模型文件/JSONL/manifest 四种消费形式，每日三次增量更新

## 适用场景

- 用 pandas/DuckDB 分析 HF 生态的发布趋势与许可分布
- 追踪已从 hub 下架或改名的模型及其历史指标
- 按 license_family='oss' 筛选开放许可模型做选型参考

## 场景标签

 · 领域:AI 生态/开放数据集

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8a427d203538` · [字段定义](../../DATASET.md)*
