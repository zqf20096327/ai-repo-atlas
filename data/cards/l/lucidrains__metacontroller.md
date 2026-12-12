# lucidrains/metacontroller

⭐ 107 · Jupyter Notebook · MIT · 推送 2026-11-05 · [GitHub](https://github.com/lucidrains/metacontroller) · 个人维护

**科研复现：Google 论文 MetaController 的 PyTorch 实现**

lucidrains 对论文《Emergent temporal abstractions in autoregressive models enable hierarchical reinforcement learning》（Google Paradigms of Intelligence 团队）的 PyTorch 实现：提供 Transformer 与 MetaController 模块，通过潜变量在自回归模型上做时间抽象与分层强化学习训练，支持 GRPO 之外用进化策略（ES）训练最后部分，并包含 BabyAI 网格世界任务的行为克隆与发现阶段训练、线性探测等贡献。以 pip 包发布，README 以代码示例展示用法，并附论文引用条目。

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

- 论文提出的 MetaController 分层强化学习方法的 PyTorch 实现
- 支持以进化策略（ES over GRPO）训练最后部分
- 包含 BabyAI 网格世界任务的行为克隆与发现阶段训练（社区贡献）
- 以 pip 包 metacontroller-pytorch 提供

## 适用场景

- 复现论文中的分层强化学习实验
- 在自回归模型上研究时间抽象与潜变量机制
- 在 BabyAI 类网格世界环境上做行为克隆实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of the MetaController proposed in Emergent temporal abstractions in autoregressive models enable hier
> L10: $ pip install metacontroller-pytorch
> L35: from metacontroller import Transformer, MetaController

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/metacontroller 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 106 --> 108
    line [107, 107]
```

2026-11-13 107 → 2026-12-12 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `91a3a22aa31b` · [字段定义](../../DATASET.md)*
