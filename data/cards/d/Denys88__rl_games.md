# Denys88/rl_games

⭐ 1,415 · Jupyter Notebook · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Denys88/rl_games) · 个人维护

**PyTorch 强化学习库：PPO/SAC 训练 GPU 并行环境**

面向 GPU 向量化仿真的强化学习实现，基于 PyTorch 提供 PPO（含非对称 actor-critic）与 SAC 算法，单进程驱动数千并行环境，支持多 GPU DistributedDataParallel、RNN 策略、population-based training、self-play、多智能体训练与 ONNX 导出。可直接在 Isaac Lab、MJLab、EnvPool、MyoSuite 等环境上训练，实验跟踪集成 Weights and Biases，提供 Colab 示例与实时查看器。通过 PyPI 安装，支持 uv 管理；Python ≥3.11。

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

- PPO 与 SAC 算法的 PyTorch 实现，单 GPU 驱动数千并行环境
- 非对称 actor-critic、RNN 策略、Triton GAE、torch.compile 支持
- DistributedDataParallel 多 GPU 训练与 population-based training
- ONNX 导出与带键盘控制的实时查看器

## 适用场景

- 训练四足、人形机器人运动控制策略
- MuJoCo/Atari/DM Control 任务的高吞吐强化学习训练
- 灵巧手操作等 sim-to-real 项目中训练策略并导出 ONNX 部署
- 星际争霸多智能体挑战等自博弈训练

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3:  High-performance reinforcement learning for GPU-vectorized simulation.
> L4: PPO and SAC in PyTorch, thousands of environments per GPU, multi-GPU training, asymmetric actor-critic, ONNX export.

## 星数曲线

```mermaid
xychart-beta
    title "Denys88/rl_games 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 1407 --> 1416
    line [1408, 1409, 1410, 1411, 1413, 1414, 1415, 1415]
```

2026-11-20 1,408 → 2026-12-19 1,415（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3de186cba746` · [字段定义](../../DATASET.md)*
