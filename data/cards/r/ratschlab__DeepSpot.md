# ratschlab/DeepSpot

⭐ 109 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ratschlab/DeepSpot) · [官网](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3) · 组织维护

**从H&E病理图像预测空间转录组的深度学习模型**

苏黎世联邦理工学院 ratschlab 团队发布的深度学习模型，从 H&E 组织病理学图像预测空间基因表达。采用 deep-set 网络将 spot 建模为子切片包并结合邻域上下文，依赖预训练病理学基础模型（UNI、H-optimus-0、Phikon）提取切片特征。支持 Visium spot 级与 Xenium 单细胞级两种分辨率（DeepSpot/DeepCell），提供预训练权重、notebook 教程与超过 5600 万 spot 的 TCGA 预测数据集。安装通过 git clone 加 conda 环境与 pip；需另行下载病理基础模型权重。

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

- 从 H&E 图像预测空间转录组，支持 Visium spot 级与 Xenium 单细胞级分辨率
- deep-set 架构建模 sub-spot 包与邻域 spot 包以整合空间上下文
- 提供 Visium 与 Xenium 数据上的预训练权重及 notebook 教程
- 公开 3780 例 TCGA 样本、约 8TB 的预测空间转录组数据

## 适用场景

- 用自己的 H&E 切片生成虚拟空间转录组数据
- 复现论文中的 Visium/Xenium 预测流程
- 下载 TCGA 预测数据做癌症空间基因表达分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L42: We introduce DeepSpot, a novel deep-learning model that predicts spatial transcriptomics from H&E images. DeepSpot 
> L47: **Workflow of DeepSpot**: H&E slides are first divided into tiles, each corresponding to a spot. For each spot, we 

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-23"]
    y-axis "stars" 106 --> 110
    line [107, 108, 109, 109]
```

2026-11-24 107 → 2026-12-23 109（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2aa3eb3e4c6f` · [字段定义](../../DATASET.md)*
