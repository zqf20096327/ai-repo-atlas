# Aminiwow/aminiformer

⭐ 7 · Python · 推送 2026-12-05 · [GitHub](https://github.com/Aminiwow/aminiformer) · 个人维护

**皇室战争实时卡牌对战 Transformer 策略网络与训练代码公开版**

该仓库发布用于 Clash Royale 实时对战 AI 的策略网络与训练机制：先从人类回放做多头模仿学习，再经自博弈 PPO 持续训练，训练可无人值守运行多天。核心机制包括类型化 token 棋盘编码、竞争风险模型的出牌时机决策、KV cache 流式推理、非对称 critic 及 34 条监控规则与晋级门控。注意：游戏环境、数据管线、训练权重与调优超参不随仓库发布，且当前未授予许可证（保留所有权利）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模仿学习 + 自博弈 PPO 两阶段训练管线
- 竞争风险门控决定出牌时机，指针网络选卡与落点
- KV cache 流式推理，逐步推进时序编码器
- 34 条监控规则与配对对局晋级门控

## 适用场景

- 学习实时卡牌游戏策略网络的建模方式
- 参考无人值守自博弈强化学习的监控与晋级机制
- 研究模仿学习到 PPO 的过渡训练流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: **AminiFormer** is the policy network and training machinery behind my AI for *Clash Royale*. It learns the game fr
> L21: - **A policy that reads the whole board.** Every unit, building, projectile, card and recent event is a typed token

## 星数曲线

```mermaid
xychart-beta
    title "Aminiwow/aminiformer 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-06 6 → 2026-12-10 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a1945d01a206` · [字段定义](../../DATASET.md)*
