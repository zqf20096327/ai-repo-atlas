# ViTAE-Transformer/Remote-Sensing-RVSA

⭐ 472 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ViTAE-Transformer/Remote-Sensing-RVSA) · 组织维护 · 中文 README

**面向遥感任务的开源 RVSA 视觉 Transformer 模型与代码库**

论文《Advancing Plain Vision Transformer Towards Remote Sensing Foundation Model》（IEEE TGRS'22）官方仓库，包含代码、预训练权重与测试结果。提出旋转变尺寸窗口注意力（RVSA）替代全注意力，处理遥感图像的大尺寸与多方向目标。在 MillionAID 数据集上 MAE 预训练，并提供目标检测（DOTA/DIOR-R，Oriented R-CNN）、场景分类（UCM/AID/NWPU）、语义分割（Potsdam/iSAID/LoveDA，UperNet）的微调配置、训练日志与模型权重。依赖 OBBDetection 与 MMSegmentation 框架，另提供 MindSpore/Jittor/PaddlePaddle 分类推理框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提出 RVSA（旋转变尺寸窗口注意力）机制
- 提供 MillionAID 数据集上的 MAE 预训练权重（ViT-B/ViTAE-B）
- 覆盖检测、分类、分割三类遥感任务的微调配置与模型
- 提供 MindSpore/Jittor/PaddlePaddle 框架的分类推理实现

## 适用场景

- 用预训练权重微调遥感目标检测模型（DOTA/DIOR-R）
- 对遥感图像做场景分类
- 对遥感影像做语义分割（Potsdam/iSAID/LoveDA）

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L91: This repository contains codes, models and test results for the paper "Advancing Plain Vision Transformer Towards R
> L93: We resort to plain vision transformers with about 100M and make the first attempt to propose large vision models cu
> L117: ### Object Detection

## 星数曲线

```mermaid
xychart-beta
    title "ViTAE-Transformer/Remote-Sensing-RVSA 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 470 --> 473
    line [471, 472, 472]
```

2026-12-23 471 → 2027-01-02 472（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2b5bc98d4cd1` · [字段定义](../../DATASET.md)*
