# pytorch/rl

⭐ 3,670 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pytorch/rl) · [官网](https://pytorch.org/rl) · 组织维护

**面向 RL 研究者的模块化 PyTorch 强化学习库**

TorchRL 是基于 PyTorch 的强化学习与决策工具库，围绕 TensorDict 数据模型组织可组合组件：环境与变换、单机/异步/多进程/分布式采集器、模块化回放缓冲、策略模块与损失模块（PPO、SAC、DQN、MAPPO、Dreamer 等）、价值估计与训练器工具。数据模型统一使同一代码可从本地原型扩展到向量化、多智能体、model-based、离线工作流。通过 pip 安装，依赖 PyTorch 生态；多智能体与部分环境依赖可选第三方库。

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

- 以 TensorDict 为统一数据模型的可组合组件体系
- 采集器支持单进程、异步、多进程与分布式执行模式
- 内置 PPO/SAC/DQN/MAPPO/QMIX 等多种损失实现
- 提供 Gymnasium、DM Control、PettingZoo、Isaac Lab 等环境包装器

## 适用场景

- 训练单智能体或多智能体强化学习策略
- 搭建离线 RL 与 model-based RL 实验流程
- 机器人控制与仿真环境的策略训练与部署导出
- 从本地原型扩展到分布式数据采集的训练流水线

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L21: TorchRL is a PyTorch-native toolkit for reinforcement learning, decision making,
> L23: narrow benchmark suite: it is a collection of composable pieces for building RL
> L290: Examples include PPO, SAC, DQN, TD3, REDQ, IQL, CQL, Decision Transformer,

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/rl 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3637 --> 3673
    line [3640, 3641, 3643, 3645, 3646, 3647, 3648, 3650, 3651, 3652, 3654, 3659, 3661, 3662, 3664, 3666, 3669, 3670, 3669, 3670]
```

2026-11-29 3,640 → 2026-12-28 3,670（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f945211e5872` · [字段定义](../../DATASET.md)*
