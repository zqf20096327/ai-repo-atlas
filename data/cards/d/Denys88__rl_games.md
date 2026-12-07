# Denys88/rl_games

⭐ 1,413 · Jupyter Notebook · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Denys88/rl_games) · 个人维护

**面向 GPU 向量化仿真的强化学习训练库**

基于 PyTorch 的强化学习算法实现与训练框架，包含 PPO（支持非对称 actor-critic）与 SAC。单进程在单 GPU 上驱动数千个并行环境，支持 DistributedDataParallel 多 GPU 训练、RNN 策略、Triton GAE、torch.compile、population-based training、self-play、多智能体训练与 ONNX 导出。可直接在 Isaac Lab、MJLab、EnvPool、MyoSuite 等环境上训练。通过 pip 或源码安装，提供 Colab 示例与 WandB 实验跟踪；2.0.0 版本仅支持 gymnasium，TensorFlow 1.x 实现已移除。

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

- PPO 与 SAC 的 PyTorch 实现，单 GPU 驱动数千并行环境
- 多 GPU 训练（DistributedDataParallel）、非对称 actor-critic、RNN 策略
- ONNX 导出、population-based training 与 self-play
- 直接对接 Isaac Lab、MJLab、EnvPool、MyoSuite 等训练环境

## 适用场景

- 训练四足/人形机器人运动控制策略
- 灵巧手操作等 sim-to-real 强化学习任务
- MuJoCo/Atari/DM Control 的高吞吐并行训练
- 多智能体环境（如 SMAC）的强化学习实验

## 场景标签

`强化学习` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  High-performance reinforcement learning for GPU-vectorized simulation.
> L4: PPO and SAC in PyTorch, thousands of environments per GPU, multi-GPU training, asymmetric actor-critic, ONNX export.
> L34: - **Built for GPU simulators.** One process drives thousands of environments. Asymmetric actor-critic with a separa

## 星数曲线

```mermaid
xychart-beta
    title "Denys88/rl_games 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 1404 --> 1414
    line [1405, 1411, 1410, 1409, 1410, 1408, 1409, 1410, 1411, 1413, 1413]
```

2026-11-07 1,405 → 2026-12-07 1,413（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eebec183d369` · [字段定义](../../DATASET.md)*
