# weightspacelabs/theta

⭐ 806 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/weightspacelabs/theta) · [官网](weightspacelabs.ai/theta) · 组织维护

**把神经网络权重编入潜空间并解码还原的基础模型**

Theta 提供 200M/1B/3B 三个 transformer 检查点，以条件 VAE 架构将 PyTorch 模型权重编码为可微潜表示，并可解码回功能网络；3B 检查点在 5 万个开源模型上训练（源自 Hugging Face 320 万模型）。支持 LAPE 层级条件与文本描述条件、管线本地保存/加载、经 Transformers 加载核心模型，附可复现实验 notebook 与评测模型 zoo，代码 MIT 许可。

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

- 将模型权重编码进紧凑可微潜空间并可解码还原
- 200M/1B/3B 三个检查点在 Hugging Face 提供
- 支持 LAPE 层级条件与文本描述条件（可选 Qwen3-Embedding-8B 向量）
- 提供 Embed/Refine/Train 三个 Colab notebook 与评测模型 zoo

## 适用场景

- 为 PyTorch 模型获取权重潜空间嵌入用于比较分析
- 在潜空间中对权重做精炼或优化以减少训练步数
- 复现论文中的重建与潜空间优化实验

## 场景标签

 · 领域:机器学习研究/权重空间学习

## 证据(README 行号)

> L3: **A foundation model of neural networks**
> L5: Encode model weights into a compact, differentiable latent space—and decode them back into functional networks.
> L26: Its largest checkpoint is a 3B-parameter transformer

## 星数曲线

```mermaid
xychart-beta
    title "weightspacelabs/theta 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 468 --> 817
    line [497, 625, 684, 716, 743, 769, 788]
```

2026-12-10 497 → 2026-12-17 788（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `886cf7ab36fd` · [字段定义](../../DATASET.md)*
