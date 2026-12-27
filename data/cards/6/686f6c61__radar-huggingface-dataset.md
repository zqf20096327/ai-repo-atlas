# 686f6c61/radar-huggingface-dataset

⭐ 28 · CC-BY-4.0 · 推送 2026-12-27 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**面向分析者的 HuggingFace 模型开放数据集：元数据、许可、指标与中文档案**

由 HF//RADAR 生成的开源版本化数据集，覆盖 Hugging Face 上 26 万余个模型：规范化元数据、三分类许可（license_family）、每日 likes/下载量时间序列、已下架模型（tombstones）与重命名记录，并为每个模型生成西班牙语技术档案（多数含英文翻译）。每天三次增量更新，提供 Parquet 六表、按模型 JSON/MD 文件、bulk JSONL 与 manifest 校验。数据来自 HF API 与趋势列表，档案由语言模型撰写、可能含错误，指标序列最长保留 180 天。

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

- 六张 Parquet 表：模型元数据、日度指标序列、西/英档案、下架墓碑、重命名记录
- 自建 license_family 许可三分类，可过滤 oss 开源许可子集
- 记录 hub 不公开的下架模型及其下架模式与存活时长
- manifest.json 附 SHA-256 与大小，支持版本化 release 复现分析

## 适用场景

- 用 pandas/DuckDB 分析 HuggingFace 生态的许可分布与发布趋势
- 追踪某个模型下架前的指标变化与存活时间
- 按 license_family 过滤只分析开源许可模型
- 查阅模型的西班牙语技术档案

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L18: repositorio es su salida de datos y se actualiza tres veces al día.
> L76: |Tabla|Filas|Qué es|

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 22 --> 29
    line [23, 24, 23, 24, 25, 26, 27, 28, 28]
```

2026-11-28 23 → 2026-12-27 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `38a1e8f534f7` · [字段定义](../../DATASET.md)*
