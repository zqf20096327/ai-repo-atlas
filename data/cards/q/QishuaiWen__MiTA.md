# QishuaiWen/MiTA

⭐ 81 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/QishuaiWen/MiTA) · 组织维护

**给视觉研究者的 Top-k 混合高效注意力机制 PyTorch 实现**

NeurIPS 2026 论文 Mixture-of-Top-k Attention 的官方 PyTorch 实现。MiTA 从 fast-weight 视角统一既有高效注意力方法，以可变形 fast-weight 专家与可复用 top-k 集合改进 MoE 注意力与 top-k 注意力。仓库提供 mita 包（含 MiTA 及多种经典/新式高效注意力变体），可作为插件模块用于其他任务；另发布 MiTA-DeiT、MiTA-ViT-5 图像分类与 MiTA-Segmenter 语义分割模型代码及 ImageNet-1K 上的 Model Zoo 权重。使用前需安装 flash-attn==2.6.3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mita 包提供 MiTA 纯实现，可作插件模块嵌入其他任务
- 包内含多种 MiTA 变体及经典/新式高效注意力机制实现
- 提供五维高效注意力方法分类体系
- 发布 DeiT/ViT-5 分类与 Segmenter 分割模型及 checkpoint

## 适用场景

- 在视觉 Transformer 研究中替换标准注意力模块做实验
- 图像分类与语义分割任务上训练/复现论文模型
- 对比多种高效注意力机制的实现与精度开销

## 场景标签

 · 领域:机器学习/计算机视觉研究

## 证据(README 行号)

> L3: This repository is the official PyTorch implementation of our NeurIPS 2026 paper:
> L11: **Mi**xture-of-**T**op-k **A**ttention (**MiTA**) is a novel attention mechanism that adopts a fast-weight perspect
> L32: We provide a pure implementation of MiTA in the package mita, which can be a plug-in module in other tasks.

## 星数曲线

```mermaid
xychart-beta
    title "QishuaiWen/MiTA 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-14", "2026-12-21"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-12-03 79 → 2026-12-21 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `75e7af968b9b` · [字段定义](../../DATASET.md)*
