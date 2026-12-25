# christina3asuka-maker/lung-ct-segmentation

⭐ 3 · Python · 推送 2026-12-23 · [GitHub](https://github.com/christina3asuka-maker/lung-ct-segmentation) · 个人维护 · 中文 README

**肺部 CT 肺实质分割课程项目：DICOM 到定量实验的完整流水线**

面向课程综合设计的医学影像分割项目，提供从原始 DICOM 读取、预处理（肺窗归一化、QC 报告）、掩膜预标注（lungmask 自动标注）、U-Net 2D/2.5D 与 BANet 训练、3D 解剖先验后处理到配对显著性检验的全链路。在 LIDC-IDRI 数据上给出 test 30 例定量结果，并在 6 GB 显存的 RTX 4050 上实验。环境由 PowerShell 一键脚本搭建（conda + torch cu121），依赖锁定于 requirements.lock.txt，附 Gradio 演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DICOM/NIfTI → npy 预处理并生成逐病例 QC 报告
- U-Net 2D/2.5D 与 BANet 边界双头模型及 3D 后处理消融实验
- 配对显著性检验与 3-seed 稳定性评估脚本
- Gradio 演示（二分类与三分类）与无数据时跑通全链路的合成体模生成器

## 适用场景

- 在消费级 GPU 上复现肺部 CT 分割实验流程
- 学习 DICOM 预处理、数据质控与分割评价指标的实现
- 作为医学影像分割课程或入门实验的参考工程

## 场景标签

`教程课程` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L7: 构建一条从原始 DICOM 到可解释肺实质分割的完整流水线，并以**定量实验**回答三个问题：
> L85: - [x] U-Net 2D 基线（Dice 0.9846 / HD95 1.26 mm）
> L93: - [x] Gradio 演示（`app/demo.py` 二分类、`app/demo_mc.py` 三分类）

## 星数曲线

```mermaid
xychart-beta
    title "christina3asuka-maker/lung-ct-segmentation 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `39b3a9f419f6` · [字段定义](../../DATASET.md)*
