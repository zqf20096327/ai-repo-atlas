# billpsomas/icir

⭐ 56 · Python · MIT · 推送 2026-10-25 · [GitHub](https://github.com/billpsomas/icir) · [官网](https://vrg.fel.cvut.cz/icir/) · 组织维护

**组合图像检索论文官方实现与 i-CIR 基准数据集**

NeurIPS 2025 论文 Instance-Level Composed Image Retrieval 的官方实现，包含两部分：BASIC——免训练的 VLM 组合图像检索方法，通过 LAION 统计做特征标准化、对比 PCA 投影、查询扩展与 Harris 融合生成检索结果；i-CIR——202 个实例、约 75 万图、1,883 条组合查询的实例级基准，含视觉/文本/组合硬负样本。提供数据下载、特征提取与检索评测脚本，输出 mAP 结果，供研究者复现与评测。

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

- BASIC 免训练方法：特征标准化 + 对比 PCA 投影 + 查询扩展 + Harris 融合
- i-CIR 基准：202 实例、约 750K 图像、1,883 条组合查询与丰富硬负样本
- 支持 CLIP ViT-L/14 与 SigLIP 两种骨干及 5 种检索方法
- 提供 tar 包与 Hugging Face WebDataset 两种数据集下载方式

## 适用场景

- 复现论文中 BASIC 在 i-CIR 上的组合图像检索结果
- 在含硬负样本的实例级基准上评测自己的 CIR 方法
- 下载带人工核验正负样本的实例级检索数据集

## 场景标签

`模型评测` `多模态` `语义搜索` · 领域:评测与运维

## 证据(README 行号)

> L20: Official implementation of our **B**aseline **A**pproach for **S**urpr**I**singly strong **C**omposition (**BASIC**
> L22: **TL;DR**: We introduce **BASIC**, a training-free VLM-based **method** that centers and projects image embeddings,
> L33: This repository contains a clean implementation for performing composed image retrieval (CIR) on **i-CIR** dataset 

## 星数曲线

```mermaid
xychart-beta
    title "billpsomas/icir 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-10-30 56 → 2026-12-02 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ca8471d067d4` · [字段定义](../../DATASET.md)*
