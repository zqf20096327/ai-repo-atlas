# NX-AI/vision-lstm

⭐ 489 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NX-AI/vision-lstm) · 组织维护

**为开发者提供 xLSTM 视觉骨干网络的 PyTorch 实现与预训练模型**

Vision-LSTM（ViL）是 xLSTM 在计算机视觉上的适配版本，仓库提供 PyTorch 实现、ImageNet-1K 预训练权重与完整训练/评估流水线（分类、分割、VTAB-1K 等）。两种使用方式：仅取架构时可用 torchhub 一行加载或将 vision_lstm 文件夹复制进自有代码库（timm 风格独立实现）；训练复现则按 SETUP.md/RUN.md 操作。提供 VisionLSTM 与 VisionLSTM2 两个版本，后者为推荐版本，前者保留向后兼容。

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

- torchhub 单行加载预训练模型或随机初始化权重
- timm 风格的独立架构实现，可复制到自有代码库
- 提供 ImageNet-1K 预训练权重（vil2-tiny 78.3%、vil2-small 81.5% 等）与预训练日志
- 完整训练/评估流水线，配置与超参数公开

## 适用场景

- 将 ViL 作为图像分类任务的骨干网络加载使用
- 在自己的代码库中集成 vision_lstm 架构实现
- 复现论文中的分类与分割训练实验
- 在 VTAB-1K 基准上评估模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: Pytorch implementation and pre-trained models of Vision-LSTM (ViL), an adaption of xLSTM to computer vision.
> L17: This code-base supports simple usage of Vision-LSTM with an "architecture-only" implementation and

## 星数曲线

```mermaid
xychart-beta
    title "NX-AI/vision-lstm 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-26"]
    y-axis "stars" 488 --> 491
    line [490, 489, 489]
```

2026-11-27 490 → 2026-12-26 489（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4a2da17a0815` · [字段定义](../../DATASET.md)*
