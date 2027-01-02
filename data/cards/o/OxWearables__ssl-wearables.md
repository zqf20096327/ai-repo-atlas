# OxWearables/ssl-wearables

⭐ 178 · Jupyter Notebook · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/OxWearables/ssl-wearables) · [官网](https://oxwearables.github.io/ssl-wearables/) · 组织维护

**为科研人员提供可穿戴加速度计数据的自监督预训练模型与训练流程**

论文《Self-supervised learning for Human Activity Recognition Using 700,000 Person-days of Wearable Data》的官方实现。基于 UK-Biobank 等加速度计数据，以多任务自监督（Arrow of Time、Permutation、Time-warp）预训练 feature_extractor，分类器部分需用户在下游任务上自行训练。提供预训练模型下载、conda/pip 环境安装、自监督训练与微调评估脚本，以及 Capture-24、WISDM、PAMAP2 等基准的 F1 结果表和处理后的数据集文件。许可声明面向学术研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供基于 UK-Biobank（10 万受试者）、Capture-24、Rowlands 的预训练模型下载
- 三种自监督预训练任务：Arrow of Time、Permutation、Time-warp
- 含自监督训练与下游微调评估脚本及数据预处理代码
- 附多个公开活动识别基准的 F1 结果与处理后数据集

## 适用场景

- 在自己的可穿戴活动识别数据上微调预训练模型
- 复现论文的自监督训练与基准评估
- 使用 data_parsing 脚本自行处理公开加速度计数据集

## 场景标签

`科研工具` `微调` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository is the official implementation of Self-supervised learning for Human Activity Recognition Using 700,
> L21: The first part of these models is a `feature_extractor`, pre-trained using self-supervised learning. The second par
> L60: ## Pre-trained Models

## 星数曲线

```mermaid
xychart-beta
    title "OxWearables/ssl-wearables 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-26", "2027-01-02"]
    y-axis "stars" 173 --> 179
    line [174, 175, 176, 177, 178, 178]
```

2026-12-12 174 → 2027-01-02 178（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b2d5f32e378a` · [字段定义](../../DATASET.md)*
