# AungPyaeSoneUCS/LatentDiffusion

⭐ 4 · Jupyter Notebook · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AungPyaeSoneUCS/LatentDiffusion) · [官网](https://github.com/AungPyaeSoneUCS/LatentDiffusion) · 组织维护

**潜在扩散模型论文的官方代码库：文本生成图像、修复与模型训练**

论文《High-Resolution Image Synthesis with Latent Diffusion Models》的配套实现，提供推理与训练代码：检索增强扩散（RDM）、文本生成图像、图像修复、ImageNet 类条件采样、无条件模型采样，以及自编码器与 LDM 的训练流程（含 LSUN/CelebA-HQ/FFHQ/ImageNet 数据准备脚本）。通过 conda 环境安装依赖，预训练权重需手动 wget 下载；提供模型动物园列出各 checkpoint 的 rFID/PSNR 指标。使用需 GPU（脚本含 CUDA_VISIBLE_DEVICES 配置）。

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

- 提供 RDM、文本生成图像、修复、类条件/无条件采样多种推理脚本
- 含自编码器与 LDM 的训练配置与数据准备流程
- 模型动物园列出预训练 checkpoint 的 rFID/PSNR 指标
- 检索增强模式支持 Openimages 与 ArtBench 两种检索数据库

## 适用场景

- 复现潜在扩散模型的论文实验
- 用文本提示生成或修复图像
- 在自己的数据集上训练 LDM 模型

## 场景标签

`图像生成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L4: **High-Resolution Image Synthesis with Latent Diffusion Models**
> L40: We include inference code to run our retrieval-augmented diffusion models (RDMs) as described in https://arxiv.org/
> L104: ## Text-to-Image

## 星数曲线

```mermaid
xychart-beta
    title "AungPyaeSoneUCS/LatentDiffusion 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-29 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6f970461eb90` · [字段定义](../../DATASET.md)*
