# jihoonkr/Human-level-control-through-deep-reinforcement-learning

⭐ 58 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jihoonkr/Human-level-control-through-deep-reinforcement-learning) · 个人维护

**DQN 论文的 TensorFlow 2 复现，供 RL 学习者训练 Atari 游戏**

对论文 Human-level control through deep reinforcement learning（DQN）的第三方实现，用 TensorFlow 2 编写并做性能优化。通过 main.py 训练或游玩 gym 的 Atari 2600 NoFrameskip 环境（Atlantis、Boxing、Breakout、Pong 四款验证可复现），Tensorboard 记录 Q 值、损失、奖励等指标。默认环境为 CPU-only，GPU 运行需替换为 tensorflow-gpu；作者在 RTX 2080 Ti 上给出结果。附论文 BibTeX。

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

- Deep Q Network 论文的 TensorFlow 2 复现实现
- 训练/游玩 gym Atari 2600 NoFrameskip 环境，支持训练与加载权重两种模式
- Tensorboard 记录 Q 值、epsilon、损失、奖励、测试分数等指标
- 提供 virtualenv + pip 的安装与运行流程

## 适用场景

- 学习 DQN 时对照论文复现训练 Atari 游戏
- 加载已训练权重让模型游玩 Pong/Breakout
- 用 Tensorboard 观察 DQN 训练过程中的指标变化

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: This repository implements the notable paper: **Human-level control through deep reinforcement learning**.
> L10: This paper is widely known for a famous video clip, which surpasses human's playing by a large gap. The paper uses 
> L14: * Employed ***TensorFlow 2*** with performance optimization

## 星数曲线

```mermaid
xychart-beta
    title "jihoonkr/Human-level-control-through-deep-reinforcement-learning 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-18 58 → 2026-12-21 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b90a0c47fa46` · [字段定义](../../DATASET.md)*
