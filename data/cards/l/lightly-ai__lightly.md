# lightly-ai/lightly

⭐ 3,839 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lightly-ai/lightly) · [官网](https://docs.lightly.ai/self-supervised-learning/) · 组织维护

**面向 CV 研究者的自监督学习与潜在世界模型 PyTorch 库**

LightlySSL 是一个基于 PyTorch 的自监督学习框架，提供 MoCo、SimCLR、DINO、MAE 等 24 个视觉模型实现与 LeWM 世界模型，以模块化方式暴露损失函数与模型头等底层组件，支持自定义 backbone、PyTorch Lightning 分布式训练与 timm 模型骨干。README 提供 ImageNet/CIFAR 等基准结果、Colab 笔记本与教程。开源版本不含 Docker 与一键预训练功能，该能力由商业版本提供。要求 Python 3.8+（3.13 暂不支持），依赖 PyTorch≥1.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 24 个自监督学习模型（MoCo/SimCLR/DINO/MAE/LeJEPA 等）及 LeWM 世界模型
- 模块化暴露损失函数、模型头，支持自定义 backbone 与 timm 模型
- 支持 PyTorch Lightning 多 GPU 分布式训练
- 提供各模型 Colab 笔记本、教程与 ImageNet/CIFAR-10 基准

## 适用场景

- 在自己的图像数据集上训练自监督预训练表示
- 复现或实验对比不同对比学习/掩码建模方法
- 为检测、分割任务预训练 Detectron2 backbone
- 训练可规划动作的世界模型（LeWM）

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: Lightly**SSL** is a computer vision framework for self-supervised learning and latent world models.
> L142: pip3 install lightly

## 星数曲线

```mermaid
xychart-beta
    title "lightly-ai/lightly 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3821 --> 3841
    line [3822, 3831, 3832, 3831, 3833, 3832, 3835, 3834, 3833, 3835, 3836, 3835, 3836, 3838, 3840, 3839, 3839]
```

2026-11-07 3,822 → 2026-12-07 3,839（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `85d6509981d1` · [字段定义](../../DATASET.md)*
