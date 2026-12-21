# 686f6c61/radar-huggingface-dataset

⭐ 26 · JavaScript · CC-BY-4.0 · 推送 2026-12-20 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**西语策展的 HuggingFace 模型开放数据集：元数据、许可、下架档案**

由 HF//RADAR 自动生成的版本化开放数据集，收录 Hugging Face Hub 上 240,756 个模型的规范化元数据、许可三分类（oss/non-commercial/unknown）、每日 likes 与下载时序、20,183 条已下架模型档案（tombstones）与 9,074 条改名记录，并为每个模型生成西语技术卡片（92% 附英译）。数据以 Parquet 六表、按模型 JSON/MD 文件、bulk JSONL 与 manifest 四种形态发布，每日三次增量更新，CI 校验模式一致性，SHA-256 供下载核验。生成方为流水线而非交互应用，卡片由语言模型撰写并自述可能含错。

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

- 六张 Parquet 表覆盖元数据、时序指标、双语文案、下架与改名记录
- license_family 三分类许可归类，可用 list_contains 过滤
- tombstones 保留 hub 不公告的下架模型及其生命周期模式
- manifest.json 含每表大小与 SHA-256，CI 校验与每小时失效检查

## 适用场景

- 用 pandas/DuckDB 分析 Hugging Face 生态的发布与许可趋势
- 追踪某模型的 likes/下载历史或下架、改名事件
- 为模型挑选工作流查找西语或英语的技术说明卡片

## 场景标签

 · 领域:AI 生态/开放数据

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L48: La API de Hugging Face responde cómo está un modelo hoy. Este dataset permite
> L196: - **Fichas.** Las redacta un modelo de lenguaje a partir de la model card y

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 20 --> 27
    line [21, 23, 24, 23, 24, 25, 26, 26]
```

2026-11-22 21 → 2026-12-21 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `769eee33259f` · [字段定义](../../DATASET.md)*
