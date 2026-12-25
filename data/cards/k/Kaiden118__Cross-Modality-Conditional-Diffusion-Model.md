# Kaiden118/Cross-Modality-Conditional-Diffusion-Model

⭐ 29 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Kaiden118/Cross-Modality-Conditional-Diffusion-Model) · 个人维护

**面向科研人员的 T1/T2 MRI 跨模态条件扩散模型生成框架**

CMCD 是基于 DDPM 的跨模态医学图像翻译项目，实现 T1 加权与 T2 加权 MRI 之间的相互生成。核心机制包括解剖结构一致性引导（ASCG）、Unet 中的交叉注意力条件引导、无分类器引导（CFG）以及 MSE+L1+SSIM 复合损失，输入输出针对单通道灰度图优化。训练数据来自 BraTS2019/2020，需归一化并转为 PNG；训练日志同步到 wandb。Python ≥3.9，pip 安装依赖后运行 train.py/test.py；交叉注意力训练需高显存 GPU，作者建议默认关闭。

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

- ASCG 解剖结构一致性引导，约束去噪过程中的解剖保真
- 交叉注意力条件引导（cond_encoder 提取 T1 条件特征）
- CFG 无分类器引导与 MSE+L1+SSIM 复合损失
- 支持 checkpoint 恢复训练与可调 cfg_scale/timesteps

## 适用场景

- 在缺少某一加权序列时从另一模态生成对应 MRI 图像
- 基于 BraTS 数据复现或改进跨模态扩散翻译实验
- 研究条件扩散模型在医学图像中的结构保持机制

## 场景标签

`图像生成` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L4: This project implements a cross-modality medical image translation framework based on the Denoising Diffusion Probab
> L10: * **Anatomy-Consistent Structural Guidance (ASCG)**: The core technical innovation of the CMCD framework, designed 

## 星数曲线

```mermaid
xychart-beta
    title "Kaiden118/Cross-Modality-Conditional-Diffusion-Model 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-16", "2026-12-25"]
    y-axis "stars" 28 --> 31
    line [29, 30, 29, 29]
```

2026-11-26 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e1d6bb6e107f` · [字段定义](../../DATASET.md)*
