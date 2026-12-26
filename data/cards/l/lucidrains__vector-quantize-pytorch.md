# lucidrains/vector-quantize-pytorch

⭐ 4,038 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/vector-quantize-pytorch) · 个人维护

**PyTorch 向量/标量量化方法库，供建模者集成**

PyTorch 实现的向量与标量量化库，最初从 DeepMind 的 TensorFlow 实现转写而来，通过指数移动平均更新码本。收录多篇论文中的量化技术：ResidualVQ、GroupedResidualVQ、RandomProjectionQuantizer、SimVQ、FSQ/ResidualFSQ、FSP、LFQ/ResidualLFQ、Latent Quantization 等，并提供 kmeans 初始化、rotation trick、死码本处理（降维、余弦相似度、过期码淘汰、正交正则）等选项。以 pip 包发布，需配合 PyTorch 使用，面向构建生成模型或离散表示的研究者与开发者。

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

- 提供 VectorQuantize、ResidualVQ、GroupedResidualVQ 等多种量化器实现
- 实现 FSQ、LFQ、SimVQ、FSP、RandomProjectionQuantizer 等论文量化方法
- 内置码本 kmeans 初始化、rotation trick、死码本复活与正交正则等技术选项
- 支持多进程下码本同步及视频/序列形状输入

## 适用场景

- 为 VQ-VAE / VQ-GAN 类图像生成模型添加离散潜在表示
- 音频压缩与神经编解码研究中搭建残差量化模块
- 语音建模中使用随机投影量化器做 masked speech modeling
- 视频生成模型中接入 LFQ 量化（如 MagViT 类工作）

## 场景标签

 · 领域:深度学习/模型组件

## 证据(README 行号)

> L5: A vector quantization library originally transcribed from Deepmind's tensorflow implementation, made conveniently in
> L12: $ pip install vector-quantize-pytorch
> L19: from vector_quantize_pytorch import VectorQuantize

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/vector-quantize-pytorch 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4027 --> 4039
    line [4028, 4029, 4030, 4032, 4031, 4032, 4033, 4034, 4035, 4036, 4037, 4038, 4038]
```

2026-11-27 4,028 → 2026-12-26 4,038（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5b40f9f71065` · [字段定义](../../DATASET.md)*
