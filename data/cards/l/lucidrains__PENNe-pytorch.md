# lucidrains/PENNe-pytorch

⭐ 16 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/lucidrains/PENNe-pytorch) · 个人维护

**PENNe 分子模型的 PyTorch 实现：面向生物分子尺度建模**

lucidrains 维护的 PENNe 论文配套 PyTorch 实现，对应论文《PENNe: Enabling Quantum-Mechanical Accuracy at Biomolecular Scale》。README 提供 pip 安装命令与一段 Python 用法示例（导入 PENNe 类并构建模型），并列出所引用论文的 BibTeX，包括 directional message passing（DimeNet 类方法）、E(n) 等变图神经网络、GLU 变体与 Attention Residuals 等来源。以 PyTorch 库形式提供，供研究者构建分子等变神经网络。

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

- 提供 PENNe 模型的 PyTorch 实现
- pip install 一行安装（PENNe-pytorch）
- README 附用法示例与完整引用文献（E(n) 等变 GNN、方向性消息传递等）

## 适用场景

- 在生物分子尺度数据上构建等变神经网络模型
- 复现或基于 PENNe 做分子建模研究
- 作为 PyTorch 组件集成到分子机器学习流水线中

## 场景标签

 · 领域:科研/分子机器学习

## 证据(README 行号)

> L5: Implementation of PENNe, Enabling Quantum-Mechanical Accuracy at Biomolecular Scale
> L10: $ pip install PENNe-pytorch
> L16: import torch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/PENNe-pytorch 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-31"]
    y-axis "stars" 7 --> 17
    line [8, 11, 15, 16, 16]
```

2026-12-05 8 → 2026-12-31 16（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9e0cd835fa9c` · [字段定义](../../DATASET.md)*
