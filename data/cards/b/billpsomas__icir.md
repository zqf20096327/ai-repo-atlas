# billpsomas/icir

⭐ 56 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/billpsomas/icir) · [官网](https://vrg.fel.cvut.cz/icir/) · 组织维护

**面向研究者的实例级组合图像检索论文实现与基准数据集**

NeurIPS 2025 论文的官方实现仓库，包含两部分：BASIC——一种免训练的 VLM 组合图像检索方法，通过 LAION-1M 统计居中特征、对比 PCA 投影、查询扩展与 Harris 融合组合图像与文本相似度；以及 i-CIR——包含 202 个实例、约 75 万图像、1,883 条组合查询的实例级检索基准，含视觉/文本/组合硬负样本。支持 CLIP/SigLIP 骨干，输出 mAP 结果，代码 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BASIC 免训练方法：特征标准化、对比 PCA 投影、查询扩展、Harris 融合
- i-CIR 基准：202 实例、约 750K 图像、1,883 组合查询、丰富硬负样本
- 支持 CLIP ViT-L/14 与 SigLIP 两种骨干，多种检索方法（basic/sum/product/image/text）
- 数据集提供 tarball 与 Hugging Face WebDataset 两种下载格式

## 适用场景

- 在实例级组合图像检索基准上评测视觉语言模型
- 复现论文中 BASIC 方法的 mAP 结果
- 为细粒度视觉检索研究获取带硬负样本的数据集

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L20: Official implementation of our **B**aseline **A**pproach for **S**urpr**I**singly strong **C**omposition (**BASIC**
> L22: **TL;DR**: We introduce **BASIC**, a training-free VLM-based **method** that centers and projects image embeddings,
> L33: This repository contains a clean implementation for performing composed image retrieval (CIR) on **i-CIR** dataset 

## 星数曲线

```mermaid
xychart-beta
    title "billpsomas/icir 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-10 56 → 2026-12-09 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `18abb1df258f` · [字段定义](../../DATASET.md)*
