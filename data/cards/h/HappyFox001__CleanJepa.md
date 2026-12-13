# HappyFox001/CleanJepa

⭐ 446 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/HappyFox001/CleanJepa) · 个人维护

**面向 ML 研究者的纯 PyTorch JEPA 与潜在世界模型库**

以可读、模块化为目标的纯 PyTorch 框架，实现图像、视频与多模态 JEPA 及动作条件潜在世界模型（I-JEPA、V-JEPA、LeWM、DINO-WM 等）。各组件（编码器、掩码器、预测器、目标函数、优化器 Muon/WSD）经注册表与扁平 YAML 预设组合，recipes/ 中的训练脚本显式展示完整循环，无隐藏 Trainer 类。支持 from_pretrained 加载官方权重（含 Meta I-JEPA/V-JEPA）、torch.compile、BF16、DDP/FSDP2 及可选 Triton 内核。要求 Python 3.10+、PyTorch 2.1+，可 pip 安装或从源码安装。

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

- 实现图像、视频、多模态 JEPA 与动作条件潜在世界模型（LeWM、LpWM、DINO-WM、V-JEPA 2-AC 等）
- 编码器/掩码器/预测器/目标函数经注册表与扁平 YAML 预设正交组合
- 一行 from_pretrained 加载官方权重，包括 Meta I-JEPA 与 V-JEPA
- 显式训练循环脚本与快速 CPU 测试

## 适用场景

- 复现或研究 JEPA 系列自监督表征学习方法
- 训练动作条件潜在世界模型并配合 CEM/MPPI 等规划器做规划实验
- 在冻结特征上运行线性/kNN/attentive 探针与检索评估

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Readable, modular PyTorch framework for general representation JEPAs and latent world models.
> L19: CleanJepa builds **image, video, and multimodal JEPAs** alongside **action-conditioned latent world models**:

## 星数曲线

```mermaid
xychart-beta
    title "HappyFox001/CleanJepa 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 30 --> 513
    line [70, 162, 280, 393, 442, 451, 460, 473, 446]
```

2026-12-03 70 → 2026-12-13 446（+376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e67604edae1a` · [字段定义](../../DATASET.md)*
