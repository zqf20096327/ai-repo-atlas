# hli1221/imagefusion_resnet50

⭐ 84 · MATLAB · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hli1221/imagefusion_resnet50) · 个人维护 · 中文 README

**红外与可见光图像融合的研究代码（ResNet+ZCA）**

论文《Infrared and Visible Image Fusion with ResNet and zero-phase component analysis》（Infrared Physics & Technology, 2019）的配套 MATLAB 代码，作者 Hui Li、Xiao-Jun Wu、Tariq S. Durrani。README 说明融合方法、ZCA 操作效果、ZCA 与 L1-norm 操作、Resize 与 soft-max 操作及实验结果；运行需要 MatConvNet 与 ResNet-50，并提供引用条目，附联系方式供提问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ResNet-50 与 ZCA 结合的红外/可见光融合方法实现
- MATLAB/MatConvNet 环境
- README 展示 ZCA、L1-norm、Resize 与 soft-max 各步骤效果及实验结果
- 提供 BibTeX 引用条目

## 适用场景

- 复现论文中的红外与可见光图像融合实验
- 研究 ZCA 白化在图像融合中的作用
- 基于该代码开展图像融合方向的后续实验

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: # Infrared and Visible Image Fusion with ResNet and zero-phase component analysis
> L20: You will need the following tools to run this codes:
> L21: - MatConvNet

## 星数曲线

```mermaid
xychart-beta
    title "hli1221/imagefusion_resnet50 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 83 --> 85
    line [84, 84]
```

2026-12-23 84 → 2026-12-25 84（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `209c1726d789` · [字段定义](../../DATASET.md)*
