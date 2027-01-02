# muhamadusman/Assist

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/muhamadusman/Assist) · [官网](https://doi.org/10.1038/s41597-024-03073-x) · 组织维护

**论文配套代码：用 GAN 与扩散模型生成脑肿瘤 MRI 并训练分割网络**

Scientific Data 2024 论文的配套代码库：在 BraTS 2020/2021 数据集上训练五个生成模型（Progressive GAN、StyleGAN1–3、扩散模型），生成含四种 MR 序列及配套分割掩码的合成图像，再用 U-Net 与 Swin transformer 分割网络验证合成数据的有效性。各模型文件夹基于上游仓库（含 TensorFlow 与 PyTorch 实现），每个模型需独立环境，部分脚本含需修改的硬编码路径；训练好的模型与合成图像发布在 AIDA Data Hub。面向医学影像研究者复现论文实验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个生成模型（Progressive GAN/StyleGAN1-3/扩散模型）训练与采样代码
- 合成图像经 U-Net 与 Swin transformer 分割网络定量评估（Dice 达真实数据的 80%–90%）
- 每个模型生成四种 MR 序列及配套肿瘤分割掩码
- 训练模型与合成数据在 AIDA Data Hub 公开分享

## 适用场景

- 在无法共享真实数据的场景下共享脑肿瘤 MRI 的合成替代数据
- 复现或扩展论文中 GAN 与扩散模型的合成图像对比实验
- 基于合成数据训练分割网络做数据增广研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: This repository contains the code for our paper *Brain tumor segmentation using synthetic MR images - A comparison 
> L5: Paper

## 星数曲线

```mermaid
xychart-beta
    title "muhamadusman/Assist 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7064bf93c4d` · [字段定义](../../DATASET.md)*
