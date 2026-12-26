# dariocazzani/pytorch-AE

⭐ 97 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dariocazzani/pytorch-AE) · 个人维护

**PyTorch 实现的三种自编码器训练代码库**

以 PyTorch 实现并支持训练三种自编码器模型：Vanilla AE（瓶颈层映射）、VAE（隐变量服从先验分布约束）与 ACAI（对抗约束插值，用 critic 网络预测插值系数）。通过 python 虚拟环境安装 torch/torchvision 依赖后，用 train.py 命令行参数指定模型类型、数据集、batch size 等选项进行训练，README 含结果展示区块。面向学习或实验自编码器的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Vanilla AE、VAE、ACAI 三种自编码器
- train.py 命令行支持模型、数据集、embedding 维度等参数配置
- 基于 PyTorch/torchvision 构建

## 适用场景

- 在 EMNIST 等数据集上训练和复现自编码器
- 学习对比 AE/VAE/ACAI 的结构差异

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: This repo contains an implementation of the following AutoEncoders:
> L31: pip install torch torchvision
> L36: python train.py --help

## 星数曲线

```mermaid
xychart-beta
    title "dariocazzani/pytorch-AE 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 96 --> 98
    line [97, 97]
```

2026-12-25 97 → 2026-12-26 97（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b529cc61eed7` · [字段定义](../../DATASET.md)*
