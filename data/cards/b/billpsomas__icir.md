# billpsomas/icir

⭐ 56 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/billpsomas/icir) · [官网](https://vrg.fel.cvut.cz/icir/) · 组织维护

**NeurIPS 2025 论文官方实现：免训练组合图像检索方法与基准数据集**

论文 "Instance-Level Composed Image Retrieval" 的官方代码仓库，包含两部分：BASIC——基于 CLIP/SigLIP 视觉语言模型的免训练组合图像检索方法（特征中心化、对比 PCA 投影、查询扩展、Harris 融合四步），以及 i-CIR——含丰富难负样本的实例级组合图像检索基准（202 实例、约 75 万图像、1,883 条组合查询）。提供数据集下载（tar 包与 Hugging Face WebDataset）、特征提取与检索运行脚本，输出 mAP 结果表。面向图像检索方向的研究者。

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

- BASIC 免训练方法：中心化 + 对比 PCA 投影 + 查询扩展 + Harris 融合
- i-CIR 基准：202 实例、~750K 图像、1,883 条组合查询、丰富视觉/文本/组合难负样本
- 支持 tar 包与 Hugging Face WebDataset 两种数据集下载格式，支持浏览器在线浏览数据
- 实现 basic/sum/product/image/text 多种检索方法，输出 mAP 结果 CSV

## 适用场景

- 在自己的研究上对比实例级组合图像检索结果
- 下载带难负样本标注的组合检索基准做评测
- 用 CLIP/SigLIP 特征复现论文中的免训练检索流程

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L21: Official implementation of our **B**aseline **A**pproach for **S**urpr**I**singly strong **C**omposition (**BASIC**
> L34: This repository contains a clean implementation for performing composed image retrieval (CIR) on **i-CIR** dataset 

## 星数曲线

```mermaid
xychart-beta
    title "billpsomas/icir 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-13 56 → 2026-12-12 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `215a265419cf` · [字段定义](../../DATASET.md)*
