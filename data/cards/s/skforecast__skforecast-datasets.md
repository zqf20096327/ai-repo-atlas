# skforecast/skforecast-datasets

⭐ 17 · Python · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/skforecast/skforecast-datasets) · [官网](https://skforecast.org) · 组织维护

**为 skforecast 库及其教程提供时间序列预测数据集**

skforecast 库所用数据集的集中存放仓库，同时收录相关教程使用的数据。每个数据集附简短描述、原始来源引用、URL、分隔符、索引列、日期格式与频率等元信息，以 CSV 或 parquet 形式提供；较大数据集托管在 Hugging Face 上。用户可通过各数据集的 URL 直接下载，或在 Python 中调用 skforecast 库的 fetch_dataset() 函数按名称获取，例如 fetch_dataset(name="h2o")。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 h2o、bike_sharing、vic_electricity、store_sales、m4_daily 等多类时间序列数据集
- 每个数据集附来源引用、URL、索引列、日期格式与频率等元信息
- 支持通过 skforecast 库的 fetch_dataset() 函数按名称获取
- 大型数据集托管于 Hugging Face，文件格式含 CSV 与 parquet

## 适用场景

- 为 skforecast 时间序列预测教程准备示例数据
- 按名称一键获取现成的时间序列数据集进行实验
- 查找数据集的原始来源与字段格式说明

## 场景标签

 · 领域:机器学习/数据集

## 证据(README 行号)

> L3: This repository contains datasets used in the skforecast library. It also contains datasets used in related tutorial
> L5: All datasets included have a short description as well as the original source. They can be downloaded from the url o

## 星数曲线

```mermaid
xychart-beta
    title "skforecast/skforecast-datasets 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9edceaa692f5` · [字段定义](../../DATASET.md)*
