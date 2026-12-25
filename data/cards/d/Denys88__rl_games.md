# Denys88/rl_games

⭐ 1,416 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Denys88/rl_games) · 个人维护

**面向 GPU 向量化仿真的 PyTorch 强化学习训练库**

以 PyTorch 实现 PPO 与 SAC 的强化学习库，单进程驱动单 GPU 上数千个并行环境，支持多 GPU DistributedDataParallel 训练、非对称 actor-critic、RNN 策略、种群训练、self-play、掩码动作与 ONNX 导出，可直接接入 Isaac Lab、MJLab、EnvPool、MyoSuite 等仿真环境。通过 PyPI 或源码安装，Python 3.11–3.14，推荐搭配 PyTorch 2.2+ 与 CUDA；提供 Colab 示例、Weights & Biases 实验追踪，旧版 Isaac Gym 用 1.6.5 版本。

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

- PPO（含非对称 actor-critic）与 SAC 的 PyTorch 实现
- 单 GPU 数千并行环境、多 GPU 训练与 ONNX 导出
- 直接在 Isaac Lab、MJLab、EnvPool、MyoSuite 上训练
- 支持多智能体训练、self-play、种群训练与 W&B 追踪

## 适用场景

- 训练四足/人形机器人运动控制与灵巧操作策略
- 用 EnvPool 高吞吐跑 MuJoCo/Atari/DM Control 基准
- sim-to-real 流程中训练并导出 ONNX 策略
- 复现 DeXtreme、DexPBT 等论文的 RL 训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  High-performance reinforcement learning for GPU-vectorized simulation.
> L4: PPO and SAC in PyTorch, thousands of environments per GPU, multi-GPU training, asymmetric actor-critic, ONNX export.
> L121: ## Implemented in PyTorch

## 星数曲线

```mermaid
xychart-beta
    title "Denys88/rl_games 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 1408 --> 1417
    line [1409, 1410, 1411, 1413, 1414, 1415, 1416, 1416]
```

2026-11-26 1,409 → 2026-12-25 1,416（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9cd6845611b5` · [字段定义](../../DATASET.md)*
