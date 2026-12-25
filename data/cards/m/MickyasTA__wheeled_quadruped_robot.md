# MickyasTA/wheeled_quadruped_robot

⭐ 10 · Python · NOASSERTION · 推送 2026-07-19 · [GitHub](https://github.com/MickyasTA/wheeled_quadruped_robot) · 个人维护

**用 Isaac Lab+PPO 训练自平衡轮式四足机器人的 RL 项目**

在 NVIDIA Isaac Lab 2.3.2 中注册 Gymnasium 环境训练轮式四足机器人：后轮直立平衡（0.828 m 目标高度）与平衡行驶两类任务，含粗糙地形课程变体，共注册 7 个任务、4 个预训练策略随仓库提供。策略采用非对称 actor-critic，actor 仅读机载可测量（IMU、关节编码器），critic 使用仿真特权信号并在部署时丢弃。物理 200 Hz、控制 50 Hz，数千并行环境 GPU 训练，兼容 rsl_rl/rl_games/SB3/skrl 四种训练库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 非对称 actor-critic：actor 仅用机载传感观测量
- 4 个预训练策略随 pretrained/ 目录提供
- 粗糙地形任务带 terrain-level 课程（1-6 cm 随机粗糙度+缓坡）
- 机器人描述以 ROS 2 ament 包提供 URDF/xacro 并导出 USD

## 适用场景

- 学习 Isaac Lab 的 manager-based RL 环境写法
- 复现或扩展轮腿混合构型的自平衡控制
- 在 Isaac Sim 中做大规模并行策略训练与评估

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: The robot stands pitched up, balancing segway-style on its two rear wheels. Using massively parallel simulation in *
> L45: This project trains a **wheeled quadruped**, a four-legged robot whose rear feet are driven wheels, to **balance an

## 星数曲线

```mermaid
xychart-beta
    title "MickyasTA/wheeled_quadruped_robot 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a57c3914fdd0` · [字段定义](../../DATASET.md)*
