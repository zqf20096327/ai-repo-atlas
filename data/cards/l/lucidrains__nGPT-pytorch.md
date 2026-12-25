# lucidrains/nGPT-pytorch

⭐ 299 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lucidrains/nGPT-pytorch) · 个人维护

**nvidia nGPT 的 PyTorch 快速实现库**

lucidrains 对 NvidiaAI nGPT 论文的 PyTorch 实现，将表征学习置于超球面上进行；另提供纯欧氏变体 eGPT，其中投影、注意力相似度与输出 logits 均基于 L2 距离和 CenterNorm。附 Enwik8 训练脚本，依赖 PyTorch。README 指出该网络可在持续学习与可塑性丧失的语境下研究。适合研究者在自有任务上复现与实验该归一化 Transformer 结构。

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

- nGPT 的超球面表征学习 PyTorch 实现
- 提供纯欧氏变体 eGPT（L2 自注意力 + CenterNorm）
- 附 Enwik8 训练脚本 train.py 与 train_euclidean.py

## 适用场景

- 复现 nGPT 论文中的归一化 Transformer 结构
- 在语言建模任务（如 Enwik8）上实验超球面训练
- 研究持续学习与可塑性丧失问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Quick implementation of nGPT, learning entirely on the hypersphere, from NvidiaAI. The question is whether there is 
> L16: $ pip install nGPT-pytorch
> L23: from nGPT_pytorch import nGPT

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/nGPT-pytorch 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 298 --> 300
    line [299, 299]
```

2026-12-23 299 → 2026-12-25 299（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b9b4e42e2614` · [字段定义](../../DATASET.md)*
