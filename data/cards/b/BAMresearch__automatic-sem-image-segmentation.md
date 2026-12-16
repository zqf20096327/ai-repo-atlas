# BAMresearch/automatic-sem-image-segmentation

⭐ 86 · Jupyter Notebook · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/BAMresearch/automatic-sem-image-segmentation) · 组织维护

**训练神经网络自动分割电子显微镜图像的科研工作流**

伴随 2020 年 Scientific Reports 论文发布的完整工作流：先用 WGAN 与 CycleGAN 基于模拟掩码生成训练图像，再训练 UNet 对 SEM/TSEM 图像做语义分割与分类；仓库同时提供已训练模型、人工标注数据集（Zenodo 托管）、ImageJ 插件（beta）以及度量计算脚本。用户将图像放入 Input_Images、轮廓掩码放入 Input_Masks 后运行 StartProcess.py 完成训练与推理，支持按粒子类型分子目录分别训练。Keras v3 后端可在 tensorflow 与 pytorch 间切换；多 GPU 训练不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供论文所用已训练的分割与分类神经网络模型
- WGAN+CycleGAN 生成合成图像对，UNet 完成语义分割
- 支持 tensorflow/pytorch 双后端（Keras v3）与多粒子类型分目录训练
- 附带 ImageJ 插件（beta）可直接推理

## 适用场景

- 对颗粒团聚体 SEM 图像批量做自动分割与粒径统计
- 为特定材料/成像条件的粒子训练专属分割网络
- 在 ImageJ 中直接调用已训练模型处理显微图像

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L14: 	- **Trained Neural Network Models:** Contains the fully trained neural networks for SEM image segmentation trained
> L18:  * **ImageJ Plugin:** Contains an ImageJ Plugin (beta version) that allows to use the fully trained neural networks
> L29:  *Several particle types (version 1.3.0 and later):* If your images show particle types that look very different (e

## 星数曲线

```mermaid
xychart-beta
    title "BAMresearch/automatic-sem-image-segmentation 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 81 --> 87
    line [82, 83, 85, 86, 86]
```

2026-11-17 82 → 2026-12-16 86（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e8e7da77db69` · [字段定义](../../DATASET.md)*
