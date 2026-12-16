# weightspacelabs/theta

⭐ 788 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/weightspacelabs/theta) · [官网](weightspacelabs.ai/theta) · 组织维护

**为研究者编码神经网络权重到潜空间的基础模型库**

Theta 是权重空间学习基础模型：将 PyTorch 模型权重编码进可微潜空间并解码回可用网络，支持 LAPE 层级条件与文本描述条件引导解码。最大检查点为 3B 参数 transformer，在 5 万个 Hugging Face 开源权重模型上训练。用于权重嵌入比较、重建、潜空间精炼与优化，README 提供精度/加速基准表、实验 notebook 与评估模型动物园。代码 MIT 许可，检查点各有独立条款。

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

- 编码/解码模型权重到可微潜空间的 WeightSpacePipeline
- LAPE 与描述双条件信号引导自定义架构解码
- 提供 200M/1B/3B 三个检查点及可复现评估模型动物园
- 附 Embed/Refine/Train 实验笔记本与 Colab 入口

## 适用场景

- 为已有 PyTorch 模型生成权重嵌入并比较模型相似度
- 在潜空间中对权重做精炼或替代优化以减少训练步数
- 复现博客中的权重空间学习实验

## 场景标签

 · 领域:机器学习研究/权重空间学习

## 证据(README 行号)

> L5: Encode model weights into a compact, differentiable latent space—and decode them back into functional networks.
> L26: Its largest checkpoint is a 3B-parameter transformer
> L89: Use Theta to obtain an embedding for a PyTorch model and decode it back into a PyTorch model.

## 星数曲线

```mermaid
xychart-beta
    title "weightspacelabs/theta 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 470 --> 796
    line [497, 625, 684, 716, 743, 769]
```

2026-12-10 497 → 2026-12-16 769（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `318ecd726c46` · [字段定义](../../DATASET.md)*
