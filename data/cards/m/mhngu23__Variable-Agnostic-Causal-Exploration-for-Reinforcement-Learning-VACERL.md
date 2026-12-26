# mhngu23/Variable-Agnostic-Causal-Exploration-for-Reinforcement-Learning-VACERL

⭐ 10 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mhngu23/Variable-Agnostic-Causal-Exploration-for-Reinforcement-Learning-VACERL) · 个人维护

**给稀疏奖励 RL 智能体做因果探索的论文代码**

ECML PKDD 2024 论文《Variable Agnostic Causal Exploration for Reinforcement Learning》的源码实现。机制分三步：注意力挑出关键的观察-动作步骤、构建连接这些步骤的因果图、以内禀奖励或子目标层级引导智能体探索；无需人工定义因果变量。提供 notebook 走查示例，依赖 Python 3.10 与 PyTorch/stable-baselines3 等库，日志写入 Weights & Biases（可离线），无固定版本的环境文件。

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

- 注意力+因果图+内禀奖励/子目标层级的三步探索机制
- 支持 MiniGrid、MiniHack、FrozenLake、Fetch 机器人等环境
- 提供 AAMAS 2024 教程的 FrozenLake notebook 走查
- 附带 PPO、HER、HAC 等基线算法实现

## 适用场景

- 在稀疏奖励的网格世界实验中运行因果探索算法
- 复现论文在机器人任务上的实验结果
- 研究无需人工定义因果变量的内在动机方法

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L4:  ECML PKDD 2024. Exploration guided by cause and effect, without being told what the causal variables are.
> L15: Reinforcement learning agents waste many steps when rewards are sparse. **VACERL** finds which past steps *caused*
> L36: pip install torch stable-baselines3 minigrid gymnasium gym gymnasium-robotics wandb \

## 星数曲线

```mermaid
xychart-beta
    title "mhngu23/Variable-Agnostic-Causal-Exploration-for-Reinforcement-Learning-VACERL 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `690e33d650b4` · [字段定义](../../DATASET.md)*
