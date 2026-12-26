# ModuRL/ModuRL

⭐ 34 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ModuRL/ModuRL) · [官网](https://modurl.dev) · 个人维护

**Rust 深度强化学习框架：训练算法与环境集成库**

面向 Rust 的深度强化学习框架，提供 PPO、A2C、SAC、DDPG、TD3、DQN 等训练算法，以及环境接口、模型、策略分布、replay buffer、参数调度与日志组件。通过类型化 builder 让张量形状、设备、网络与优化器配置保持显式，各部件可替换。基于 burn 张量库构建，crate 发布于 crates.io，文档在 docs.rs。README 声明项目处于早期开发阶段，公共 API 可能变动；MuJoCo 与 Atari 集成依赖原生库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 7 种训练算法（PPO/A2C/SAC/DDPG/TD3/DQN/Double DQN）
- 类型化 builder 在编译期要求各算法组件并校验配置
- 环境覆盖 classic control、Box2D、MuJoCo、Atari，含向量化与多线程接口
- 内置与 Stable-Baselines3、CleanRL 的端到端训练吞吐基准套件

## 适用场景

- 在 Rust 项目中训练强化学习智能体（如 CartPole、Atari）
- 需要显式控制设备、网络拓扑与训练状态的场景
- 替换环境、策略分布或日志组件做定制化 RL 实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: `ModuRL` is a deep reinforcement learning framework for Rust. Learn more at modurl.dev.
> L10: It provides training algorithms, environments, models, policy distributions, storage, schedules, and logging. Tenso
> L52: - Training algorithms: PPO, A2C, SAC, DDPG, TD3, DQN, and Double DQN.

## 星数曲线

```mermaid
xychart-beta
    title "ModuRL/ModuRL 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e48cece07dbd` · [字段定义](../../DATASET.md)*
