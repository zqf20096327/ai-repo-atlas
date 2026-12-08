# Biohub/VisCy

⭐ 108 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/Biohub/VisCy) · [官网](https://biohub.github.io/VisCy/) · 组织维护

**单细胞表型分析显微镜图像的深度学习视觉模型管线**

VisCy 是用于训练与部署计算机视觉模型的深度学习管线，面向单细胞分辨率的基于图像的表型分析。以 uv workspace monorepo 组织为四个子包：viscy-data（显微镜数据加载与 Lightning DataModules）、viscy-models（UNet/对比学习/VAE 架构）、viscy-transforms（GPU 加速图像变换）、viscy-utils（共享 ML 基础设施），并附 Cytoland（无标记图像虚拟染色细胞器）与 DynaCLR（细胞动态自监督对比学习）两个应用。README 注明项目处于 beta 阶段，API 可能随版本变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个 PyPI 子包覆盖数据加载、模型架构、GPU 图像变换与共享基础设施
- Cytoland 应用从无标记图像虚拟染色细胞器
- DynaCLR 提供细胞动态的自监督对比学习
- 文档站点与 DOI 引用入口

## 适用场景

- 对显微镜图像做单细胞分辨率的表型分析
- 训练虚拟染色模型，从无标记图像预测细胞器染色
- 对细胞动态序列做自监督表示学习

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: VisCy (blend of `vision` and `cyto`) is a deep learning pipeline for training and deploying computer vision models 
> L22: |viscy-models|Neural network architectures (UNet, contrastive, VAE)|`pip install viscy-models`|

## 星数曲线

```mermaid
xychart-beta
    title "Biohub/VisCy 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-12-03", "2026-12-08"]
    y-axis "stars" 104 --> 110
    line [105, 107, 108, 109, 108, 108]
```

2026-11-08 105 → 2026-12-08 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `04c4bf521759` · [字段定义](../../DATASET.md)*
