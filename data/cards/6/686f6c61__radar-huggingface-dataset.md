# 686f6c61/radar-huggingface-dataset

⭐ 28 · Python · CC-BY-4.0 · 推送 2026-12-22 · [GitHub](https://github.com/686f6c61/radar-huggingface-dataset) · [官网](https://radar-huggingface.686f6c61.dev) · 个人维护

**西班牙语编目的 HuggingFace 模型开放数据集，含指标与下架档案**

作为给谁解决什么的补充：面向数据科学与模型生态研究者，解决 Hugging Face API 只能查'当下状态'、无法回溯历史与下架记录的问题。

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

- 244,279 个模型的元数据与 license_family 三类许可证分类
- 560 万点每日指标序列（likes/30天下载/趋势分）
- tombstones 与 renames 表保留 hub 下架与改名记录
- 每个模型的西语技术卡片，92% 有英文版，数据每日三次增量更新

## 适用场景

- 用 DuckDB 分析 Hugging Face 上 GGUF 模型的下载趋势
- 追踪某个模型被从 hub 移除或改名的历史
- 按 license_family 过滤开源许可证模型做统计研究
- 用 pandas 批量读取模型元数据与参数量

## 场景标签

 · 领域:AI 生态/开放数据

## 证据(README 行号)

> L10: Dataset abierto y versionado sobre los modelos que se publican en Hugging
> L16: Lo genera **HF//RADAR**, un radar
> L65: |**Tablas Parquet**|Hugging Face y release `latest`|Análisis con pandas, DuckDB, Polars o `datasets`. Lo recomendad

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/radar-huggingface-dataset 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20 --> 29
    line [21, 23, 24, 23, 24, 25, 26, 27, 28]
```

2026-11-24 21 → 2026-12-23 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `467d0681ec29` · [字段定义](../../DATASET.md)*
