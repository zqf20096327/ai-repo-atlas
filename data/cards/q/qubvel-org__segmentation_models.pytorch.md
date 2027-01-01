# qubvel-org/segmentation_models.pytorch

⭐ 11,852 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/qubvel-org/segmentation_models.pytorch) · [官网](https://smp.readthedocs.io/) · 组织维护

**PyTorch 图像语义分割模型库：12 种架构与 800+ 预训练编码器**

基于 PyTorch 的 Python 图像语义分割库：提供 Unet、Unet++、DeepLabV3+、Segformer、DPT 等 12 种编码器-解码器架构，可搭配 800 余个预训练卷积与 transformer 编码器（含 timm 支持），两行代码即可创建模型；内置 Dice、Jaccard 等损失与指标，支持 ONNX 导出、torch script/trace/compile，以及 HuggingFace Hub 模型保存加载。面向计算机视觉开发者，用于训练与推理语义分割模型。部分文件受其他许可约束，商用前需检查 LICENSES。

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

- 12 种分割架构（Unet/Unet++/Segformer/DPT 等）
- 800+ 预训练编码器，含 timm 支持
- 内置 Dice/Jaccard/Tversky 等常用损失与指标
- 支持 ONNX 导出与 torch script/trace/compile

## 适用场景

- 为我的视觉项目快速搭建并训练语义分割模型
- 加载预训练 Segformer/DPT 直接做分割推理
- 竞赛或工业任务中按需选择轻量或高精度编码器

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L2: **Python library with Neural Networks for Image Semantic
> L3: Segmentation based on PyTorch.**
> L20:  - 800+ **pretrained** convolution- and transform-based encoders, including timm support

## 星数曲线

```mermaid
xychart-beta
    title "qubvel-org/segmentation_models.pytorch 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11816 --> 11856
    line [11819, 11821, 11824, 11825, 11826, 11828, 11832, 11833, 11834, 11837, 11838, 11841, 11843, 11844, 11846, 11847, 11851, 11849, 11850, 11851, 11850, 11853, 11852]
```

2026-12-02 11,819 → 2027-01-01 11,852（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `863e43025c79` · [字段定义](../../DATASET.md)*
