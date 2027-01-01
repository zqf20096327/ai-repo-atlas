# billpsomas/icir

⭐ 56 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/billpsomas/icir) · [官网](https://vrg.fel.cvut.cz/icir/) · 组织维护

**NeurIPS 2025 论文官方实现：实例级组合图像检索方法与基准数据集**

提供 BASIC（免训练、基于 VLM 的组合图像检索方法）的官方实现与 i-CIR 基准数据集。BASIC 通过特征标准化、对比 PCA 投影、查询扩展与 Harris 融合分解多模态查询；i-CIR 包含 202 个实例、约 75 万张图像、1,883 条组合查询及大量硬负样本。数据集提供 tarball、Hugging Face WebDataset、MTEB 任务三种获取方式；代码基于 CLIP/SigLIP 提取特征并运行检索，输出 mAP 结果。需 Python 3.9+ 与 PyTorch，GPU 推荐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BASIC：免训练方法，含特征标准化、对比 PCA、查询扩展、Harris 融合四步
- i-CIR 数据集：202 实例、~750K 图像、1,883 组合查询、富硬负样本
- 三种数据获取方式：tarball / HF WebDataset / MTEB 任务 ICIRIT2IRetrieval
- 实现 basic/sum/product/image/text 多种检索方法与可调参数

## 适用场景

- 在实例级组合图像检索基准上评估视觉-语言模型
- 复现论文中 BASIC 方法的 mAP 结果
- 通过在线浏览器对比 i-CIR 与 14 个既有 CIR 基准

## 场景标签

 · 领域:计算机视觉/信息检索

## 证据(README 行号)

> L22: Official implementation of our **B**aseline **A**pproach for **S**urpr**I**singly strong **C**omposition (**BASIC**
> L36: This repository contains a clean implementation for performing composed image retrieval (CIR) on **i-CIR** dataset 
> L24: **TL;DR**: We introduce **BASIC**, a training-free VLM-based **method** that centers and projects image embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "billpsomas/icir 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-12-02 56 → 2027-01-01 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1945fe1fcf3d` · [字段定义](../../DATASET.md)*
