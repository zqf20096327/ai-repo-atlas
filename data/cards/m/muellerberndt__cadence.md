# muellerberndt/cadence

⭐ 691 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**生物启发的持续学习平衡神经网络 Python 库**

Cadence 是一个 Python 库，构建在交互中持续学习的平衡网络：神经元相互传递信号直至状态收敛（settle），动作由收敛后的神经状态产生；学习通过自由相与拨动相之间的局部对比完成，不使用反向传播或冻结权重；记忆写入多头召回窗口并整合进突触权重，支持持续流式学习、奖励门控更新、可保存与续接的大脑、可生长（grow/graft）的区域组合，以及实验性的递归观察者区域（System 2）。提供 PyPI 安装与文档、Web 演示与论文，作者声明为 alpha 研究软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无反向传播的局部可塑性学习：自由相与拨动相的对比作为突触更新信号
- 持续交互学习：live 循环按觉醒/惊讶触发学习，状态与记忆随每个时刻推进
- 记忆与可扩展结构：recall heads 多头召回、brain.grow/graft 组合训练区域
- 支持 Apple silicon（MLX）与 NVIDIA GPU（PyTorch）可选后端及 Numba 加速

## 适用场景

- 在持续交互流上做在线学习与强化学习实验
- 研究局部学习、平衡传播等非反向传播学习机制
- 构建带工作记忆与召回的具身/交互式智能体原型

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn during interaction. It draws on biological
> L40: The neurons drive each other until the state meets the settling tolerance. The brain chooses
> L146: The learner compares local activities in a free and a nudged phase, without a

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 641 --> 695
    line [645, 646, 647, 648, 666, 668, 669, 677, 679, 681, 684, 688, 691, 691]
```

2026-12-02 645 → 2027-01-01 691（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2d58a906dbce` · [字段定义](../../DATASET.md)*
