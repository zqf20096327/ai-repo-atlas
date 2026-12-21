# HenBOMB/Polyfish

⭐ 23 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/HenBOMB/Polyfish) · 个人维护

**Polytopia 开源 Rust 游戏引擎与自对弈 AI 训练工具集**

Polyfish 是用 Rust 实现的《The Battle of Polytopia》游戏引擎，复刻游戏规则、地图生成与战争迷雾观测，供用户构建自己的 bot 与训练管线；引擎可无模型检查点以无头模式运行，并附浏览器模拟器用于对局与检查。仓库包含无模型内置对手、启发式 MCTS agent，以及 AlphaZero 风格的自对弈数据生成、PyTorch 训练、Elo 锚点评估与训练监控仪表盘等工具；神经管线当前仅支持 11×11 棋盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 引擎支持 12 个部落、6 种地图类型、121–900 格棋盘与战争迷雾
- 内置 Easy/Normal/Expert 无模型对手与启发式 MCTS agent
- AlphaZero 风格自对弈管线：Rust Gumbel MCTS 生成数据、PyTorch 训练 safetensors 检查点
- arena 对抗、Elo 锚点天梯与本地训练仪表盘

## 适用场景

- 为 Polytopia 规则开发自己的 bot 或训练强化学习策略
- 无头模式批量运行种子对局并用回放复现结果
- 跑通自对弈到训练到评估的完整神经管线

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Polyfish is an open-source Rust game engine for *The Battle of Polytopia*. Fork it to use the game rules, map genera
> L5: The repository also includes model-free opponents, MCTS agents, and toolkits for self-play, neural-network training,

## 星数曲线

```mermaid
xychart-beta
    title "HenBOMB/Polyfish 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-17", "2026-12-21"]
    y-axis "stars" 17 --> 24
    line [18, 19, 20, 21, 22, 23, 23]
```

2026-11-22 18 → 2026-12-21 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f0c9d184263c` · [字段定义](../../DATASET.md)*
