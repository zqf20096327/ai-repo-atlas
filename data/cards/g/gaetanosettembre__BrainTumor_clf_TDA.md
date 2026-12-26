# gaetanosettembre/BrainTumor_clf_TDA

⭐ 13 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/gaetanosettembre/BrainTumor_clf_TDA) · 个人维护

**脑瘤 MRI 检测分类的论文代码：拓扑数据分析+低秩张量分解**

论文《Enhanced MRI Brain Tumor Detection and Classification via Topological Data Analysis and Low-Rank Tensor Decomposition》的官方代码仓库。工作流包括对 MRI 提取拓扑 ROI（Ripser 持续同调）、Tucker 低秩张量分解（Tensorly），再用 Scikit-learn 进行分类，并输出混淆矩阵与分类报告及各类别（胶质瘤/脑膜瘤/垂体瘤/无瘤）ROI 可视化。依赖 Python 3.9 与 requirements.txt，数据集来自 Kaggle，采用 GPL v3 或 CC BY-SA 4.0 双许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拓扑 ROI 提取 + Tucker 分解 + 分类的一体化工作流脚本
- 基于 Ripser/Tensorly/Scikit-learn 的机器学习管线
- 提供 ROI 可视化示例与分类结果（混淆矩阵、分类报告）
- GPL v3 或 CC BY-SA 4.0 双许可

## 适用场景

- 复现论文中的脑瘤 MRI 检测与分类实验
- 在自己的 MRI 数据上运行拓扑特征提取与分类管线
- 研究拓扑数据分析在医学影像中的应用

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: This repository is the official code for the paper "Enhanced MRI Brain Tumor Detection and Classification via Topolo
> L45:  python src/workflow_ML.py # topological ROI extraction + Tucker decomposition + classification

## 星数曲线

```mermaid
xychart-beta
    title "gaetanosettembre/BrainTumor_clf_TDA 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-26"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-14 13 → 2026-12-26 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2f6f878244a6` · [字段定义](../../DATASET.md)*
