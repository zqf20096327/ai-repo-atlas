# EnergyAttention/Energy-Based-CrossAttention

⭐ 51 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/EnergyAttention/Energy-Based-CrossAttention) · 组织维护

**扩散模型文生图的能量交叉注意力论文官方实现**

NeurIPS 2023 论文 Energy-Based Cross Attention 的官方实现：在 UNet2DConditionModel 的各交叉注意力层构建潜空间图像与文本嵌入的 EBM，通过贝叶斯上下文更新（BCU）传递上下文向量的对数后验梯度，并支持基于交叉注意力输出线性组合的 zero-shot 组合生成。代码遵循 diffusers 风格，附 attention_hook 监控能量值、gamma_scheduler 等工具与四个示例脚本，实验基于 conda 环境的 Python 3.9 / PyTorch 2.0.1 / CUDA 11.7。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EnergyUNet2DConditionModel 将 UNet 交叉注意力替换为 EBCA
- 提供实图编辑、合成图编辑、多概念生成、文本引导修补四类脚本
- attention_hook 支持能量值进度监控
- 兼容 diffusers 的 modules 组织（models/pipelines/utils）

## 适用场景

- 复现论文的多概念生成与文本引导修补实验
- 对真实照片做提示词驱动的图像编辑
- 研究扩散模型中交叉注意力层的上下文更新机制

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: [**NeurIPS 2023**] This repository is the official implementation of [Energy-Based Cross Attention for Bayesian Cont
> L54:  which replaces cross-attention in ```UNet2DConditionModel``` with the proposed Energy-based Cross-attention (EBCA)
> L19: Our latent EBMs further allow zero-shot compositional generation as a linear combination of cross-attention outputs

## 星数曲线

```mermaid
xychart-beta
    title "EnergyAttention/Energy-Based-CrossAttention 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-03 51 → 2026-12-07 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `124eb5ffb6d2` · [字段定义](../../DATASET.md)*
