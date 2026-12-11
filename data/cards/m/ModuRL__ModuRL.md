# ModuRL/ModuRL

⭐ 34 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ModuRL/ModuRL) · [官网](https://modurl.dev) · 个人维护

**Rust 深度强化学习训练框架：算法、环境、模型一体化**

面向 Rust 开发者的深度强化学习框架，提供 PPO、A2C、SAC、DDPG、TD3、DQN 等训练算法，配套环境接口（经典控制、Box2D、MuJoCo、Atari）、策略分布、经验存储、参数调度与日志组件。基于 burn 张量库，张量形状、设备与优化器配置保持显式，通过类型化 builder 在调用点组装可替换组件。README 声明项目处于早期开发阶段，公共 API 可能随版本变更。含 Atari PPO/DQN 跨框架吞吐基准套件。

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

- 提供 PPO、A2C、SAC、DDPG、TD3、DQN、Double DQN 训练算法
- 环境支持单环境与向量化接口，含经典控制、Box2D、MuJoCo、Atari 集成
- 类型化 builder 设计，组件（环境/网络/分布/日志器）均可替换
- 工作区拆分为多个 crates，核心 modurl 默认特性下为纯 Rust

## 适用场景

- 在 Rust 中训练 CartPole、Atari 等环境的强化学习智能体
- 按需替换 actor-critic 网络结构、策略分布与回放设备
- 对比不同框架的 Atari 训练吞吐表现

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: `ModuRL` is a deep reinforcement learning framework for Rust. Learn more at modurl.dev.
> L10: It provides training algorithms, environments, models, policy distributions, storage, schedules, and logging. Tenso
> L52: - Training algorithms: PPO, A2C, SAC, DDPG, TD3, DQN, and Double DQN.

## 星数曲线

```mermaid
xychart-beta
    title "ModuRL/ModuRL 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-12-11"]
    y-axis "stars" 30 --> 35
    line [31, 33, 34, 34]
```

2026-11-12 31 → 2026-12-11 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9b77c429ba62` · [字段定义](../../DATASET.md)*
