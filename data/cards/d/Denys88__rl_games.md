# Denys88/rl_games

⭐ 1,418 · Jupyter Notebook · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Denys88/rl_games) · 个人维护

**面向 GPU 向量化仿真的强化学习训练库（PyTorch PPO/SAC）**

基于 PyTorch 的强化学习算法库，实现 PPO（含非对称 actor-critic）与 SAC，单进程驱动数千个并行环境，支持多 GPU 训练、RNN 策略、population-based training、self-play 与 ONNX 导出。可直接在 Isaac Lab、MJLab、EnvPool、MyoSuite 等环境中训练。通过 PyPI 或源码安装，要求 PyTorch 2.11+；1.x 版本中的 TensorFlow 实现（Rainbow DQN、A2C 等）已在本版移除，Isaac Gym 支持止于 1.6.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PPO 与 SAC 的 PyTorch 实现，单 GPU 运行数千并行环境
- 多 GPU 训练（DistributedDataParallel）与非对称 actor-critic
- ONNX 导出与带键盘控制的实时查看器
- 支持 multi-agent 训练与 population-based training

## 适用场景

- 在 Isaac Lab/MJLab 中训练机器人运动与灵巧操作策略
- 用 EnvPool 高吞吐训练 MuJoCo/Atari/DM Control 任务
- 训练好的策略导出 ONNX 做部署
- StarCraft 2 SMAC 多智能体实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  High-performance reinforcement learning for GPU-vectorized simulation.
> L4: PPO and SAC in PyTorch, thousands of environments per GPU, multi-GPU training, asymmetric actor-critic, ONNX export.
> L123: * PPO with the support of asymmetric actor-critic variant

## 星数曲线

```mermaid
xychart-beta
    title "Denys88/rl_games 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1410 --> 1418
    line [1411, 1413, 1414, 1415, 1416, 1417, 1417]
```

2026-12-03 1,411 → 2027-01-02 1,417（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8e4eaba0f9a2` · [字段定义](../../DATASET.md)*
