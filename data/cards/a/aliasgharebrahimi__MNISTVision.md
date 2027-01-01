# aliasgharebrahimi/MNISTVision

⭐ 97 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/aliasgharebrahimi/MNISTVision) · 个人维护

**轻量级 MNIST 手写数字识别模型项目（PyTorch）**

基于 PyTorch 的手写数字识别项目：自定义小型 CNN（两个卷积块+全连接层，3,766 参数，0.11 MB），在 MNIST 测试集报告 98% 准确率，训练+测试耗时 52 秒。使用 Adam 优化器与 Cross-Entropy Loss，固定随机种子保证可复现，实验通过 Weights & Biases 跟踪。安装为 git clone 加 requirements.txt 依赖，运行 python train_pipeline.py 训练。README 说明模型仅在 MNIST 上评估，不保证泛化到更复杂图像任务。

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

- 自定义 CNN 架构，3,766 参数、模型 0.11 MB
- MNIST 测试集准确率 98%，训练+测试 52 秒
- 固定随机种子与 W&B 实验跟踪
- README 含架构表、混淆矩阵与训练曲线说明

## 适用场景

- 学习一个结构清晰的 PyTorch 图像分类训练流程
- 在低端硬件上运行手写数字识别推理
- 复现带固定种子的 MNIST 分类实验

## 场景标签

 · 领域:计算机视觉/深度学习

## 证据(README 行号)

> L9: This project focuses on developing an optimized deep learning model for handwritten digit recognition, with an empha
> L134: MNISTVision uses the **MNIST dataset** for handwritten digit classification.

## 星数曲线

```mermaid
xychart-beta
    title "aliasgharebrahimi/MNISTVision 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 94 --> 98
    line [95, 96, 95, 96, 97, 97]
```

2026-12-03 95 → 2027-01-01 97（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5e9565142789` · [字段定义](../../DATASET.md)*
