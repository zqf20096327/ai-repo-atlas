# MielPopsssssss/TFT_GOAT

⭐ 18 · Python · NOASSERTION · 推送 2026-06-11 · [GitHub](https://github.com/MielPopsssssss/TFT_GOAT) · 个人维护 · 中文 README

**通过自我博弈强化学习学习《云顶之弈》的开源 RL agent**

TFT_GOAT 按 Riot 在 GDC 2024 描述的思路构建 TFT agent：用强化学习学习宏观博弈（经济、D 牌、升级、阵容、装备、强化符文、站位），战斗则由可切换的后端解析——真实的逐帧引擎作为 ground truth，以及在该引擎数据上训练的神经代理模型 CombatNet，为自我博弈提供吞吐量。内容层为数据驱动（CommunityDragon + datatft），新赛季仅需刷新数据。核心完全离线、不接触游戏客户端。项目声明 agent 目前仍输给脚本化对手，规模训练是首要挑战。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PettingZoo 8 人对局环境，自定义 CleanRL 风格 PPO 自我博弈
- 双战斗后端：逐帧引擎（真实棋子/装备/羁绊数值）+ 神经代理 P(win|board A, board B)
- CombatNet 支持从真实引擎或 Riot API 挑战者对局两种来源训练
- 内容层数据驱动，新赛季为数据刷新而非重写

## 适用场景

- 研究不完全信息多智能体自我博弈训练
- 为自动战斗棋类构建端到端 RL 环境
- 基于真实对局数据训练战斗胜负预测模型

## 场景标签

`多智能体` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L3: > An AI that learns to play **Teamfight Tactics** at a high level through **reinforcement learning / self-play**.
> L24: - a **neural surrogate** `P(win | board A, board B)` **trained on that engine** — a *fast*
> L83: |2. Macro Environment + placeholder combat|✅|Playable end-to-end PettingZoo 8-player env|

## 星数曲线

```mermaid
xychart-beta
    title "MielPopsssssss/TFT_GOAT 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 14, 15, 16, 17, 17]
```

2026-12-10 11 → 2027-01-02 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b5d491392b3f` · [字段定义](../../DATASET.md)*
