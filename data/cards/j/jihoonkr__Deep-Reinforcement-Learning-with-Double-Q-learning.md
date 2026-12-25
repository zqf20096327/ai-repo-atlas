# jihoonkr/Deep-Reinforcement-Learning-with-Double-Q-learning

⭐ 62 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jihoonkr/Deep-Reinforcement-Learning-with-Double-Q-learning) · 个人维护

**复现 Double DQN 论文的强化学习实现仓库**

实现 Hasselt 等人的 Double DQN 论文：在 DQN 基础上改用主网络选择下一状态动作、目标网络计算 Q 值，缓解 Q 值过估计。基于 TensorFlow 2 实现，通过 gym 包的 NoFrameskip 环境运行 Atari 2600 游戏，main.py 支持 --train 训练与 --play 加载已训练权重，Tensorboard 记录 Q 值、损失、奖励等指标。默认假设 CPU-only 环境，GPU 需自行替换包。作者说明实现已验证适用于 Atlantis、Boxing、Breakout、Pong 四个游戏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 论文 Double DQN 的 TensorFlow 2 实现
- 支持训练与加载权重回放两种运行模式
- Tensorboard 记录平均 Q 值、损失、奖励、测试分数等指标
- 在 Atlantis/Boxing/Breakout/Pong 四个 Atari 游戏上复现结果

## 适用场景

- 学习 Double DQN 与 DQN 的实现差异
- 在 Atari 环境中训练并对比 DQN/DDQN 曲线
- 加载已训练权重直接回放 Atari 游戏

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: This repository implements the paper: **Deep Reinforcement Learning with Double Q-learning**.
> L45: You can run Atari 2600 game with `main.py`. Running environment needs to be `NoFrameskip` from `gym` package.

## 星数曲线

```mermaid
xychart-beta
    title "jihoonkr/Deep-Reinforcement-Learning-with-Double-Q-learning 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-12-18 62 → 2026-12-25 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `93a215d5ff58` · [字段定义](../../DATASET.md)*
