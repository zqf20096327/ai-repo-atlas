# lucidrains/hippoformer

⭐ 59 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/lucidrains/hippoformer) · 个人维护

**为研究者复现 Hippoformer 论文的非官方实现**

Hippoformer 论文（将海马体启发的空间记忆机制与 Transformer 结合）的非官方实现，标注为进行中（wip）。提供 2D Grid World 训练与评估脚本：训练模型并评估分布外泛化能力、绘制涌现的空间细胞。使用 uv 作为运行入口，附带论文及网格细胞相关文献的 BibTeX 引用。面向深度学习研究者，仅含训练脚本，README 未说明提供安装好的软件包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Hippoformer 论文的非官方 PyTorch 风格实现
- 提供 2D Grid World 训练与评估脚本
- 评估分布外泛化并绘制涌现空间细胞
- 附带论文与相关文献 BibTeX 引用

## 适用场景

- 复现 Hippoformer 论文的空间记忆实验
- 研究 Transformer 与海马体空间机制结合
- 在 2D 网格世界上测试分布外泛化

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Unofficial implementation of Hippoformer, Integrating Hippocampus-inspired Spatial Memory with Transformers
> L10: $ uv run train_2d.py train # trains hippoformer on 2d grid world

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/hippoformer 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-13", "2026-12-21"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-11-22 57 → 2026-12-21 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d68d99cdc5fe` · [字段定义](../../DATASET.md)*
