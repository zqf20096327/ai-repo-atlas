# rendeirolab/LazySlide

⭐ 340 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/rendeirolab/LazySlide) · [官网](https://lazyslide.rtfd.io/) · 组织维护

**数字病理 WSI 分析 Python 框架：切片到特征与分割**

面向数字与计算病理学的全切片图像（WSI）分析 Python 框架：从原始切片完成组织检测、任意分辨率切片化、伪影 QC，提取 30+ 病理基础模型特征或任意 timm 模型特征，进行细胞分割（InstanSeg、Cellpose）与零 shot 分类、captioning、文本检索。所有结果以 SpatialData 存储，可直接接入 scanpy/anndata/squidpy 等 scverse 工具。支持 SVS/NDPI/MRXS/DICOM/CZI/iSyntax 等格式，提供 PyTorch 数据集用于自训模型。附论文（Nature Methods）与教程文档。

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

- 30+ 病理基础模型特征提取（UNI、Virchow、Prov-GigaPath、H-optimus 等）及任意 timm 模型
- 细胞/组织/伪影分割与视觉-语言模型零 shot 分类、captioning、文本搜索
- 结果以 SpatialData 存储，直接进入 scanpy/anndata/squidpy 工作流
- 内置 Agent Skill 与 llms.txt 机器可读索引供编码代理使用

## 适用场景

- 从病理切片一键完成组织检测、切片化和基础模型特征提取
- 用视觉-语言模型对切片做零 shot 分类和文本检索
- 将形态学结果与基因表达数据做空间多模态分析
- 训练自己的病理深度学习模型（PyTorch 数据集）

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L19: LazySlide is a Python framework for whole slide image (WSI) analysis in digital and computational pathology. From a
> L25: - **Segmentation**: cells (InstanSeg, Cellpose, …), tissue and artifacts
> L26: - **Vision-language models**: zero-shot classification and segmentation, slide captioning, text search (CONCH, PLIP

## 星数曲线

```mermaid
xychart-beta
    title "rendeirolab/LazySlide 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 332 --> 341
    line [334, 333, 335, 338, 339, 340, 340]
```

2026-11-18 334 → 2026-12-17 340（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3aa20479cef1` · [字段定义](../../DATASET.md)*
