# lucidrains/fast-weight-attention

⭐ 37 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/lucidrains/fast-weight-attention) · 个人维护

**快速权重情景记忆注意力机制的 PyTorch 实现**

lucidrains 维护的注意力机制实现库：提供基于注意力的快速权重情景记忆，思路类似 TTT/Titans 的 memory MLP 与 Sakana AI 的 fast weight PKM。序列按 chunk_size 分段处理，快速权重记忆跨 chunk 传递；可选 Transformer XL 式段间循环，让当前段额外关注上一段缓存的 KV。以 pip 安装的 Python 包形式提供，附带基准脚本与多篇论文引用。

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

- 快速权重情景记忆注意力机制实现
- 按 chunk 分段处理，快速权重记忆跨 chunk 传递
- 可选 Transformer XL 段间 KV 缓存循环
- 附带 toy copy 任务基准脚本 bench_transformer_xl.py

## 适用场景

- 在长序列建模实验中接入快速权重记忆机制
- 复现/研究 TTT、Titans、fast weight PKM 类方法
- 对 Transformer XL 段循环与快速权重做消融对比实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: An attention based fast weight episodic memory, in the same vein as the memory MLP from TTT / Titans and fast weight
> L14: import torch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/fast-weight-attention 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-12"]
    y-axis "stars" 34 --> 38
    line [35, 37, 37]
```

2026-11-13 35 → 2026-12-12 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3f23ec3eadc5` · [字段定义](../../DATASET.md)*
