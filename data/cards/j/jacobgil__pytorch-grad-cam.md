# jacobgil/pytorch-grad-cam

⭐ 13,030 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/jacobgil/pytorch-grad-cam) · [官网](https://jacobgil.github.io/pytorch-gradcam-book) · 个人维护

**计算机视觉模型预测解释库：生成像素归因热力图**

面向 PyTorch 的可解释性库，提供 GradCAM、HiResCAM、ScoreCAM、EigenCAM 等 18 种像素归因方法，覆盖分类、目标检测、语义分割、嵌入相似度与 CLIP 文本提示解释。通过 reshape_transform 与 model_target 两个抽象适配 ViT/SwinT 等新架构与非分类任务，支持 1D 信号（ECG/EEG）。附带解释可信度评估指标与 aug/eigen 两种平滑方法，以及 SESS 多尺度滑动窗口包装器。以 PyPI 包发布，另附多个 Jupyter 教程。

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

- 18 种像素归因方法（GradCAM/ScoreCAM/AblationCAM/EigenCAM 等）
- 支持分类、目标检测、语义分割、嵌入相似度与 CLIP
- 内置解释可信度评估指标与 aug/eigen 平滑
- 支持 ViT/SwinT 架构与 1D 信号输入

## 适用场景

- 诊断视觉模型预测依据的区域，排查误判原因
- 为检测结果或分割输出生成类别激活热力图
- 研究中对比与评估新解释方法的忠实度

## 场景标签

 · 领域:机器学习/模型可解释性

## 证据(README 行号)

> L6: # Advanced AI explainability for PyTorch
> L12: This is a package with state of the art methods for Explainable AI for computer vision.
> L17: ⭐ Comprehensive collection of Pixel Attribution methods for Computer Vision.

## 星数曲线

```mermaid
xychart-beta
    title "jacobgil/pytorch-grad-cam 星数(近 20 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 13011 --> 13031
    line [13013, 13012, 13014, 13013, 13014, 13015, 13016, 13018, 13020, 13021, 13022, 13023, 13022, 13024, 13025, 13026, 13027, 13028, 13030, 13030]
```

2026-11-16 13,013 → 2026-12-15 13,030（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f8f5d98cc0a7` · [字段定义](../../DATASET.md)*
