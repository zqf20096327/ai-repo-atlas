# shjo-april/RecurSeed_and_EdgePredictMix

⭐ 44 · Python · 推送 2026-11-24 · [GitHub](https://github.com/shjo-april/RecurSeed_and_EdgePredictMix) · 组织维护

**弱监督语义分割论文 RecurSeed/EPM 的官方实现**

论文《RecurSeed and EdgePredictMix: Single-stage learning is sufficient for Weakly-Supervised Semantic Segmentation》的官方实现仓库，面向研究者复现弱监督语义分割（仅图像级标签）方法。提供训练、推理与评估脚本，含单阶段（RS+EPM）与多阶段（随机walk+DeepLabv2/v3+）两条流程，发布预训练权重、伪标签与 VOC/COCO 数据整理版。代码在 Ubuntu 20.04 + NVIDIA GPU + CUDA 环境测试，单卡训练约需 24 小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供单阶段 RS+EPM 训练与推理完整实现
- 附带多阶段流程：随机 walk 伪掩码优化 + DeepLabv2/DeepLabv3+ 分割模型
- 发布 ResNet-50/ResNet-101 预训练权重与 VOC 伪标签
- 提供 Jupyter notebook 可视化工具

## 适用场景

- 复现论文中 VOC/COCO 上的弱监督语义分割结果
- 在只有图像级标签的数据上训练语义分割模型
- 下载官方权重直接生成预测掩码做评估

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L6: This repository is the official implementation of "RecurSeed and EdgePredictMix: Single-stage learning is sufficient
> L24: Although weakly-supervised semantic segmentation using only image-level labels (WSSS-IL) is potentially useful, its
> L75: ### 1. RecurSeed and EdgePredictMix (single-stage)

## 星数曲线

```mermaid
xychart-beta
    title "shjo-april/RecurSeed_and_EdgePredictMix 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-06 44 → 2026-12-06 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1395d2c40e86` · [字段定义](../../DATASET.md)*
