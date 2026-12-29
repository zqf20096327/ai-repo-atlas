# jan-forest/autoencodix_package

⭐ 13 · Jupyter Notebook · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/jan-forest/autoencodix_package) · [官网](https://jan-forest.github.io/autoencodix_package/) · 组织维护

**面向生信研究者的自编码器训练与多组学数据整合框架**

AUTOENCODIX 是一个用于表示学习的 Python 框架，围绕自编码器提供统一 pipeline API，覆盖预处理、训练、调参、嵌入、生成、评估、可视化与解释全流程。为生物数据设计（bulk/单细胞组学、医学与显微图像），也支持任意表格、多模态或图像数据。内置 10 种架构（vanilla/变分/本体约束/解耦/掩码/半监督/多模态/跨模态/2D/3D 卷积），基于 PyTorch 与 Lightning Fabric 运行，预训练单细胞编码器发布于 Hugging Face Hub。训练需 CPU/GPU，评估环节可与 PCA、UMAP、t-SNE 及 scikit-learn 估计器对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种自编码器架构共享同一 pipeline API，切换架构只需改类名
- 支持 csv/parquet/h5ad/MuData 表格数据与 tiff/jpg/png 2D/3D 图像
- 预训练单细胞编码器可从 Hugging Face Hub 直接嵌入数据无需训练
- 本体约束潜空间与 Captum 特征归因、LLM 辅助潜维度解释

## 适用场景

- 多组学数据的整合、聚类与插补
- 单细胞数据嵌入与合成数据生成
- 跨模态翻译（如基因表达↔图像）
- 医学影像与组学数据的联合嵌入分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: **AUTOENCODIX** is a Python framework for representation learning with autoencoders. It was designed with biologica
> L34: - **Biology first, not biology only.** Native support for bulk and single-cell omics (`csv`, `parquet`, `h5ad`, `Mu

## 星数曲线

```mermaid
xychart-beta
    title "jan-forest/autoencodix_package 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `57de17e0e361` · [字段定义](../../DATASET.md)*
