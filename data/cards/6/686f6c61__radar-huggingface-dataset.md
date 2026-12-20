# 686f6c61/radar-huggingface-dataset

⭐ 26 · JavaScript · CC-BY-4.0 · 推送 2026-12-19 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**HuggingFace 模型开源数据集：元数据、许可分类与下架记录**

由 HF//RADAR 生成的版本化开源数据仓库，收录 237,652 个 Hugging Face 模型的规范化元数据、三类许可分类、每日 likes/下载量时间序列、被移除与改名模型记录，以及每个模型的西班牙语技术卡片（93% 有英文版）。每日三次增量更新，数据以 Parquet 表、按模型的 JSON/Markdown 文件、bulk JSONL 与 manifest 四种形态提供，可用 pandas、DuckDB、Polars、datasets 等工具读取；技术卡片由语言模型基于 model card 与网络来源撰写，README 提示可能含错。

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

- 6 张 Parquet 表覆盖元数据、指标时间序列、西/英卡片、下架 tombstones 与改名记录
- 记录 hub 不公开的模型下架（19,720 条）与改名（8,944 条）事件
- license_family 将许可分为 oss / unknown / non-commercial 三类
- 每块数据附 manifest.json 含 SHA-256，每轮更新有编号 release 可复现

## 适用场景

- 分析 Hugging Face 上模型发布的组织、许可与规模分布
- 追踪模型热度趋势（likes、30 天下载、trending score）
- 查询已从 hub 消失的模型的历史数据与生命周期
- 用 DuckDB/SQL 按格式（GGUF 等）筛选下载增长最快的模型

## 场景标签

 · 领域:AI/数据集与知识聚合

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L14: inglés.
> L48: La API de Hugging Face responde cómo está un modelo hoy. Este dataset permite

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20"]
    y-axis "stars" 20 --> 27
    line [21, 23, 24, 23, 24, 25, 26]
```

2026-11-21 21 → 2026-12-20 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `76dd3f7cf082` · [字段定义](../../DATASET.md)*
