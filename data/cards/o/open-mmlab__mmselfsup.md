# open-mmlab/mmselfsup

⭐ 3,307 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/open-mmlab/mmselfsup) · [官网](https://mmselfsup.readthedocs.io/en/latest/) · 组织维护 · 中文 README

**基于 PyTorch 的自监督表征学习工具箱与基准**

OpenMMLab 项目之一，基于 PyTorch 实现的自监督表征学习工具箱。统一设置下提供多种预训练方法（MoCo、SimCLR、BYOL、MAE、BEiT 等 23 种），并标准化线性分类、SVM/Low-shot SVM、半监督分类、目标检测与语义分割等下游评测基准；采用模块化设计，接口与其他 OpenMMLab 项目一致，可与检测、分割工具箱联动做下游评估。要求 PyTorch 1.8 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 23 种自监督预训练算法，统一实验设置便于基准对比
- 标准化线性探测、半监督、检测、分割等下游评测基准
- 模块化设计，与其他 OpenMMLab 项目接口兼容
- 提供 Model Zoo、Colab 教程与用户指南

## 适用场景

- 在 ImageNet 等数据集上复现自监督预训练方法
- 为自监督表征训练自己的新算法
- 将预训练骨干迁移到检测/分割等下游任务并评测

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L57: MMSelfSup is an open source self-supervised representation learning toolbox based on PyTorch. It is a part of the O
> L65:  MMSelfsup provides state-of-the-art methods in self-supervised learning. For comprehensive comparison in all bench

## 星数曲线

```mermaid
xychart-beta
    title "open-mmlab/mmselfsup 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3305 --> 3308
    line [3306, 3307, 3307]
```

2026-12-23 3,306 → 2026-12-26 3,307（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `b2732ece0174` · [字段定义](../../DATASET.md)*
