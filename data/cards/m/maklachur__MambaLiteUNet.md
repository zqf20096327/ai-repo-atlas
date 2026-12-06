# maklachur/MambaLiteUNet

⭐ 45 · Python · 推送 2026-11-18 · [GitHub](https://github.com/maklachur/MambaLiteUNet) · [官网](https://openaccess.thecvf.com/content/CVPR2026/html/Rahman_MambaLiteUNet_Cross-Gated_Adaptive_Feature_Fusion_for_Robust_Skin_Lesion_Segmentation_CVPR_2026_paper.html) · 个人维护

**皮肤病变分割模型 MambaLiteUNet 的论文代码库**

提供 CVPR 2026 论文 MambaLiteUNet 的完整实验代码，覆盖环境搭建、依赖安装、四个皮肤病变数据集（ISIC2017/2018、HAM10000、PH2）及自定义数据集的预处理脚本、训练与测试流程。模型基于 Mamba/SSM 组件与跨门控特征融合构建轻量 UNet 结构。README 另给出模型复杂度测量方法（thop, 256×256 输入）与复现差异说明，按 Conda + pip 流程安装，需 CUDA 11.8 环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 皮肤病变分割模型代码，支持 ISIC2017/2018、HAM10000、PH2 及自定义数据集
- 提供数据预处理、训练（train.py）、测试（test.py）完整脚本
- 基于 Mamba/SSM 架构的轻量分割模型
- 说明 thop 复杂度测量口径与结果可变性因素

## 适用场景

- 在 ISIC 等皮肤病变数据集上复现论文分割结果
- 用自己的皮肤镜图像数据训练并测试分割模型
- 作为 Mamba/SSM 在医学图像分割中的应用代码参考

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: This repository provides code for **MambaLiteUNet: Cross-Gated Adaptive Feature Fusion for Robust Skin Lesion Segmen
> L108: Run the training script:
> L128: Since MambaLiteUNet incorporates Mamba-based components, we adopted a profiling approach similar to those used in 

## 星数曲线

```mermaid
xychart-beta
    title "maklachur/MambaLiteUNet 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-18", "2026-11-26", "2026-12-06"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 45]
```

2026-11-06 42 → 2026-12-06 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d9024c736681` · [字段定义](../../DATASET.md)*
