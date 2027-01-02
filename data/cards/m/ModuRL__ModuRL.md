# ModuRL/ModuRL

⭐ 34 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ModuRL/ModuRL) · [官网](https://modurl.dev) · 个人维护

**Rust 深度强化学习框架：提供训练算法与环境接口**

以 Rust 编写的深度强化学习框架，以 Cargo workspace 组织为多个 crate：核心 crate 提供 PPO/A2C/SAC/DDPG/TD3/DQN 等训练算法、MLP 模型与策略分布、经验回放与 rollout 存储、参数调度与日志（含 TensorBoard 输出）；gym crate 提供经典控制与 Box2D 环境，另有 MuJoCo 与 Atari 集成 crate（依赖原生库）。通过类型化 builder 在调用点显式配置张量形状、设备、网络与优化器。安装需 Git 与支持 edition 2024 的 Rust 工具链，从源码克隆后以 cargo 运行示例。README 声明项目处于早期开发阶段，公开 API 可能在版本间变更。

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

- 7 种训练算法（PPO/A2C/SAC/DDPG/TD3/DQN/Double DQN）
- 经典控制、Box2D、MuJoCo、Atari 环境集成，单环境与向量化接口
- 类型化 builder 显式配置设备、网络拓扑与策略分布
- 内置跨框架训练吞吐基准套件与 TensorBoard 日志

## 适用场景

- 在 Rust 中训练和运行强化学习智能体
- 为自定义环境实现 Gym trait 并接入训练流程
- 对比不同后端下的端到端训练吞吐量

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: `ModuRL` is a deep reinforcement learning framework for Rust. Learn more at modurl.dev.
> L10: It provides training algorithms, environments, models, policy distributions, storage, schedules, and logging. Tenso

## 星数曲线

```mermaid
xychart-beta
    title "ModuRL/ModuRL 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-04 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c8bbd4d3f3f4` · [字段定义](../../DATASET.md)*
