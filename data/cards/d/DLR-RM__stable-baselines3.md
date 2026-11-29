# DLR-RM/stable-baselines3

⭐ 14,070 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/DLR-RM/stable-baselines3) · [官网](https://stable-baselines3.readthedocs.io) · 组织维护

**给 RL 研究者与工程团队提供的 PyTorch 强化学习算法实现库**

以 PyTorch 实现的强化学习算法集合，是 Stable Baselines 的下一代版本，覆盖 PPO、SAC、DQN、TD3、A2C、TRPO 等算法，支持自定义环境、自定义策略、Dict 观测空间、Tensorboard 与回调机制，各算法接口统一并采用类似 sklearn 的调用语法。面向需要复现、改进与对比 RL 方法的研究者与从业者，也供初学者上手。要求使用者具备 RL 基础知识，需 Python 3.11+ 与 PyTorch >= 2.8。配套 SB3-Contrib、SBX 与 RL Zoo 等关联仓库，另有 JMLR 论文与 Colab 在线示例。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 4.7 天,年发版 3,163 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `stable-baselines3` 月下载 706,843

## 能力要点

- 提供 15+ 种强化学习算法的统一接口实现（含 Recurrent PPO、TQC、QR-DQN 等）
- 支持 Gymnasium 环境、自定义策略、Dict 观测空间与 Tensorboard
- sklearn 风格 API，一行代码即可训练模型
- 与 Weights & Biases、Hugging Face 集成用于实验跟踪与模型分享

## 适用场景

- 为新的 RL 算法研究提供对比基线
- 在自定义环境中训练和评估强化学习智能体
- 教学或入门时复现经典 RL 实验
- 训练机器人控制方向的策略模型

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: Stable Baselines3 (SB3) is a set of reliable implementations of reinforcement learning algorithms in PyTorch. It is 
> L120: Here is a quick example of how to train and run PPO on a cartpole environment:
> L164: |PPO|:x:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|

## 星数曲线

```mermaid
xychart-beta
    title "DLR-RM/stable-baselines3 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 13915 --> 14084
    line [13937, 13939, 13942, 13946, 13952, 13953, 13956, 13929, 13995, 14001, 14004, 14008, 14009, 14012, 14015, 14016, 14024, 14028, 14033, 14038, 14037, 14040, 14043, 14048, 14052, 14063, 14070]
```

2026-10-27 13,937 → 2026-11-29 14,070（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d125c0556ba7` · [字段定义](../../DATASET.md)*
