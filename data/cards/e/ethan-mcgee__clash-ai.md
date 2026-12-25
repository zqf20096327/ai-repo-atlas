# ethan-mcgee/clash-ai

⭐ 4 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ethan-mcgee/clash-ai) · 个人维护

**单一卡组克隆皇家大战 AI 代理，离线训练研究项目**

以模仿学习加 PPO 自博弈训练的《Clash Royale》游戏代理，专玩 Piggies EQ 一个卡组。训练完全离线：从 RoyaleAPI 下载 156,160 场对局回放，转换到逐 tick 精确复现的 crforge 模拟器中，先训练实体 transformer 加 LSTM 的模仿模型，再用 KL 锚定、PFSP 快照对手与 exploiter 飞行员的 PPO 联赛强化。模型经预注册退出测试评估，可导出 ONNX 在桌面可视化器中与人对战。单张 RTX 3090 Ti 即可训练，仅限研究用途，不对真人打排位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模仿学习（12.5 万场人类对局，208M 决策标签）加 PPO 自博弈训练
- crforge 模拟器逐 tick 复现 20,763 场真实对局
- 模型导出 ONNX，可在桌面可视化器中对战
- 预注册退出测试：held-out 卡组、配对种子、Wilson 区间与行为校验

## 适用场景

- 离线训练一个玩特定卡组的游戏 AI 代理
- 研究模仿学习到 PPO 自博弈的完整训练流程
- 在模拟器可视化器中与训练出的模型对战

## 场景标签

`强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  A Clash Royale agent that plays Piggies EQ, trained by imitation and PPO self-play on a tick-exact simulator, entir
> L53: - **Imitation learning.** An entity transformer with an LSTM core, distance and relation attention bias, and a whol
> L54: - **A PPO league.** Opponent decks are drawn by how often Piggies EQ meets them, weighted toward its losing matchup

## 星数曲线

```mermaid
xychart-beta
    title "ethan-mcgee/clash-ai 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e4a2f145fd58` · [字段定义](../../DATASET.md)*
