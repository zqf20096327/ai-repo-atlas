# OxWearables/Sensori

⭐ 19 · Jupyter Notebook · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/OxWearables/Sensori) · [官网](https://oxwearables.github.io/Sensori/) · 组织维护 · 中文 README

**面向科研人员的腕部运动健康基础模型工具库**

自监督基础模型，从 24 小时原始三轴腕部加速度数据中学习健康与疾病表征。仓库提供预训练（新无标注数据集）、用预训练权重提取按天健康嵌入、以及在下游健康与活动任务上评估冻结表征三类工具。预处理管线支持 CWA、GT3X、BIN、CSV 格式；嵌入为 768 维，需每日佩戴至少 22 小时。需 Python 3.13，权重托管于 Hugging Face，并附多个 NHANES/HAR 教程 notebook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在新的无标注加速度计数据集上自行预训练
- 提取 768 维日级嵌入及分钟级 CNN 特征、Transformer token 等多种输出
- 支持 CWA/GT3X/BIN/CSV 腕部加速度计格式
- 发布 13,438 名 NHANES 参与者的预计算嵌入（Zenodo）

## 适用场景

- 从大规模队列的腕部加速度数据中提取健康嵌入用于流行病学研究
- 在公开 NHANES 数据上评估健康与身体功能结局关联
- 在公开 HAR 数据集上评估活动识别表征

## 场景标签

`科研工具` `模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: Sensori is a self-supervised foundation model that learns general-purpose
> L13: - Pretrain Sensori on new, unlabelled accelerometer datasets.
> L14: - Extract day-level health representations using pretrained Sensori weights.

## 星数曲线

```mermaid
xychart-beta
    title "OxWearables/Sensori 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-26", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-01 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ce54d10557f` · [字段定义](../../DATASET.md)*
