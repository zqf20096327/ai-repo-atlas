# ViTAE-Transformer/RSP

⭐ 160 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ViTAE-Transformer/RSP) · 组织维护 · 中文 README

**遥感预训练论文官方库：提供代码、预训练权重与测试结果**

IEEE TGRS'22 论文《An Empirical Study of Remote Sensing Pretraining》的官方仓库，包含论文代码、模型与测试结果。核心工作是在迄今最大的遥感场景识别数据集 MillionAID 上从零训练 CNN 与视觉Transformer（Swin、ViTAE）骨干，对比 ImageNet 预训练与遥感预训练（RSP）在场景识别、语义分割、目标检测、变化检测等下游任务上的影响。权重通过百度云/Google 链接发布，安装与训练细节指向子目录 Readme.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 RSP-ResNet-50、RSP-Swin-T、RSP-ViTAEv2-S 三种遥感预训练骨干及权重下载（google & baidu 链接）
- 基于 MillionAID 数据集从零预训练，覆盖场景识别、语义分割、目标检测、变化检测四类下游任务
- 入选 IEEE TGRS 高被引论文

## 适用场景

- 为遥感下游任务（检测/分割/变化检测）获取遥感域预训练骨干权重
- 复现并研究 ImageNet 预训练与遥感预训练的对比实验
- 调研遥感基础模型的预训练方法

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L60: This repository contains codes, models and test results for the paper "An Empirical Study of Remote Sensing Pretrai
> L62: The aerial images are usually obtained by a camera in a birdview perspective lying on the planes or satellites, per

## 星数曲线

```mermaid
xychart-beta
    title "ViTAE-Transformer/RSP 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 158 --> 161
    line [159, 160, 160]
```

2026-12-23 159 → 2026-12-29 160（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0f7b26332633` · [字段定义](../../DATASET.md)*
