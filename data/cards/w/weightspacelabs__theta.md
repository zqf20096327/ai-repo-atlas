# weightspacelabs/theta

⭐ 851 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/weightspacelabs/theta) · [官网](weightspacelabs.ai/theta) · 组织维护

**将神经网络权重编码为潜空间并解码还原的基础模型**

Theta 是一个以模型权重为数据模态的条件 VAE 模型：将 PyTorch 模型权重压缩进潜空间，再解码回可运行的神经网络，支持潜空间精修（refinement）与潜空间优化以加速训练。提供 200M/1B/3B 三个 Hugging Face 检查点，最大模型在 5 万个开源权重模型上训练。以 pip 包形式发布，提供 WeightSpacePipeline 编码/解码接口、LAPE 与文本描述条件控制、本地 pipeline 保存/加载，并附带可复现实验的 Colab 笔记本与评估模型动物园。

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

- 权重↔潜空间的双向编码/解码（WeightSpacePipeline roundtrip）
- 三个规模检查点：200M、1B、3B，基于 Hugging Face 5 万开源模型训练
- LAPE 层级条件与文本描述条件引导解码
- notebooks/ 提供博客实验的可运行复现（Embed/Refine/Train）

## 适用场景

- 把已有 PyTorch 模型编码为潜空间嵌入做比较或检索
- 对解码权重做精修以恢复/提升模型精度
- 用潜空间优化替代 Adam 初始化加速小模型训练

## 场景标签

 · 领域:机器学习研究/权重空间学习

## 证据(README 行号)

> L3: **A foundation model of neural networks**
> L5: Encode model weights into a compact, differentiable latent space—and decode them back into functional networks.
> L26: Its largest checkpoint is a 3B-parameter transformer

## 星数曲线

```mermaid
xychart-beta
    title "weightspacelabs/theta 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 462 --> 886
    line [497, 625, 684, 716, 743, 769, 788, 806, 811, 822, 829, 832, 836, 837, 840, 841, 842, 844, 848, 850, 851, 851]
```

2026-12-10 497 → 2027-01-02 851（+354）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `533c080fa8e8` · [字段定义](../../DATASET.md)*
