# AlirezaShamsoshoara/RL-from-zero

⭐ 13 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/AlirezaShamsoshoara/RL-from-zero) · 个人维护

**从零实现的强化学习算法合集，供开发者练习与研究**

将 13 种强化学习算法（表格型 Q-learning、DQN、PPO、SAC、TD3、TRPO、A3C、DDPG、IQL 及多智能体 MAPPO/MADDPG 等）各自实现为独立的自包含包，共享统一的 Fire 命令行接口（train/demo 两命令）、YAML 配置与可选 Weights & Biases 实验记录，基于 PyTorch 与 Gymnasium/PettingZoo 环境，配套各算法的 pytest 测试套件。面向需要复习 RL 基础、进行快速实验或扩展智能体的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种算法独立成包，共享统一 CLI 与 YAML 配置结构
- 覆盖离散/连续控制、离线 RL 与多智能体（PettingZoo）场景
- 可选 W&B 实验跟踪与 best.pt 检查点保存
- 各算法附 pytest 测试套件（GAE、回放、检查点恢复等）

## 适用场景

- 从头复习并对比表格型、价值与策略梯度类 RL 算法
- 改 YAML 配置快速跑通单条训练命令做实验
- 在此代码基础上扩展自己的智能体与环境
- 配合 PettingZoo 环境研究多智能体 RL

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: RL-from-zero is a collection of reinforcement learning agents implemented from scratch to refresh RL fundamentals a
> L44: All agents expose a two-command Fire CLI (`train` and `demo`), use PyTorch under the hood, and save both periodic a

## 星数曲线

```mermaid
xychart-beta
    title "AlirezaShamsoshoara/RL-from-zero 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `280d49dab9d0` · [字段定义](../../DATASET.md)*
