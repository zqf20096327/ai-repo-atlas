# AungPyaeSoneUCS/Latent-Diffusion

⭐ 4 · Jupyter Notebook · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AungPyaeSoneUCS/Latent-Diffusion) · [官网](https://github.com/AungPyaeSoneUCS/Latent-Diffusion ) · 个人维护

**Latent Diffusion 模型代码与原理文档集，面向研究者**

基于 CVPR 2022 论文《High-Resolution Image Synthesis with Latent Diffusion Models》官方代码库（CompVis/latent-diffusion）的动手指南仓库，包含原项目全部模型与训练代码，并新增一套文档：原理讲解（DDPM、分数匹配、VAE/VQ、DDIM/PLMS）、架构拆解、逐文件代码导览与运行手册。支持文本生成图像、修补、超分辨率、类条件生成等任务，提供预训练权重下载与自训练脚本。面向想理解并复现 LDM 的读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供官方模型/训练代码及预训练权重下载脚本
- 附完整文档集：理论、架构、代码逐文件导览、运行手册
- 支持无条件/类条件生成、文生图、inpainting、超分辨率、语义布局合成
- autoencoder + U-Net 潜空间去噪 + 交叉注意力条件机制的三段式架构说明

## 适用场景

- 复现 LDM 论文中的文生图等实验
- 学习潜空间扩散模型的原理与代码实现
- 下载预训练权重进行图像生成、修补或超分辨率推理

## 场景标签

`图像生成` `教程课程` · 领域:内容生成

## 证据(README 行号)

> L7: This repository contains the official model/training code plus a documentation set that explains
> L34: The same architecture handles **unconditional generation, class-conditional generation,
> L126: |Paper/README.md|**Full paper-style explainer**: project overview, theory, code flow, how to run, and modern conte

## 星数曲线

```mermaid
xychart-beta
    title "AungPyaeSoneUCS/Latent-Diffusion 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c081de24b73a` · [字段定义](../../DATASET.md)*
