# hli1221/Imagefusion_deepfuse

⭐ 103 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hli1221/Imagefusion_deepfuse) · 个人维护 · 中文 README

**基于 DeepFuse 网络的图像融合 Tensorflow 实现**

对 ICCV2017 DeepFuse 论文 unofficial 的 Tensorflow 复现，用于曝光图像对的融合。实现为单通道 CNN 融合方法：编码器（C1、C2）提取特征，解码器（C3-C5）重建图像，训练目标是以无监督方式重建输入图像，张量加法的融合策略仅在测试阶段使用，损失函数与训练策略与原论文存在差异。使用 Microsoft COCO 数据集（8 万张，缩放至 256×256，转灰度）训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DeepFuse（ICCV2017）的无监督 CNN 图像融合实现
- encoder-decoder 结构，测试阶段以张量加法融合
- 使用 MS COCO 8 万张灰度图（256×256）训练

## 适用场景

- 对曝光不足/过度的图像对做融合实验
- 研究 DeepFuse 网络结构时作为参考代码

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Python>=3.0, TensorFlow=1.8.0
> L7: This code is based on [K. Ram Prabhakar, V Sai Srikar, R. Venkatesh Babu. DeepFuse: A Deep Unsupervised Approach for

## 星数曲线

```mermaid
xychart-beta
    title "hli1221/Imagefusion_deepfuse 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 102 --> 104
    line [103, 103]
```

2026-12-23 103 → 2026-12-26 103（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9f4d6ac6571a` · [字段定义](../../DATASET.md)*
