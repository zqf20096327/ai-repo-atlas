# jacobgil/pytorch-grad-cam

⭐ 13,024 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/jacobgil/pytorch-grad-cam) · [官网](https://jacobgil.github.io/pytorch-gradcam-book) · 个人维护

**给视觉模型开发者的像素级归因解释库（20+ CAM 方法）**

基于 PyTorch 的计算机视觉可解释性库，提供 GradCAM、ScoreCAM、EigenCAM、ShapleyCAM 等 20 余种像素归因方法，支持分类、目标检测、语义分割、嵌入相似度与 CLIP 场景，兼容 CNN 与 Vision Transformer；通过 reshape_transform 与 model_target 两个机制适配新架构与非分类任务，并附解释质量评估指标、平滑选项与批量实现。以 pip 包分发，另带示例脚本与 notebook 教程，MIT 许可。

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

- 20+ 种像素归因方法（GradCAM/ScoreCAM/EigenCAM/SESS 等）
- 支持分类、目标检测、语义分割、嵌入相似度与 1D 信号
- 通过 reshape_transform/model_target 适配 ViT 等新架构
- 内置解释可信度评估指标与 aug/eigen 平滑选项

## 适用场景

- 诊断分类或检测模型预测依据的图像区域
- 研究工作中对比与评估新解释算法
- 为 HuggingFace 图像分类模型生成可视化解释

## 场景标签

 · 领域:机器学习/可解释性工具

## 证据(README 行号)

> L12: This is a package with state of the art methods for Explainable AI for computer vision.
> L21: ⭐ Advanced use cases: Works with Classification, Object Detection, Semantic Segmentation, Embedding-similarity and 

## 星数曲线

```mermaid
xychart-beta
    title "jacobgil/pytorch-grad-cam 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12996 --> 13026
    line [12998, 13011, 13010, 13011, 13013, 13012, 13014, 13013, 13014, 13015, 13016, 13018, 13020, 13021, 13022, 13023, 13022, 13024, 13024]
```

2026-11-07 12,998 → 2026-12-07 13,024（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `89d66dc2403c` · [字段定义](../../DATASET.md)*
