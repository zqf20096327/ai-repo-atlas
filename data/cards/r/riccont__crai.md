# riccont/crai

⭐ 9 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/riccont/crai) · 个人维护

**用 PPO 自博弈离线训练皇室战争 Hog 2.6 卡组 AI 模型**

面向 Clash Royale 单一卡组（Hog 2.6 Cycle）的离线强化学习研究项目：从 Mastermind v1 起始模型出发，用 PPO 自博弈训练专用模型，模拟器为 crforge。训练侧对 45 个天梯卡组，每 80 轮用固定对局做考试并保留最优版本；模型输入仅含玩家可见信息。附 2 个 checkpoint、评估脚本与 TowerBench bot，需 Python 3.12、CUDA GPU、Java 21 与外部模拟器/模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PPO 自博弈训练单一卡组专用模型（19.4M 参数）
- 每 80 轮固定对局考试，保留最优、回退退步、拒绝消极等待版本
- 6 GB 显存可跑 768 场对局批量训练，支持 torchrun 多 GPU
- 输入仅含玩家可见信息（不含对手圣水与手牌）

## 适用场景

- 离线训练和评估皇室战争对战模型
- 研究 PPO 自博弈在游戏环境中的训练流程
- 在 TowerBench 中本地运行模型对局

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Train a Clash Royale model on Hog 2.6 Cycle, offline, with PPO self-play from a strong starting model.
> L33: - **Specialised training.** One side always plays Hog 2.6; the other plays the ladder's 45 decks.
> L37: - **Runs on modest GPUs.** 768 battles at a time in 6 GB, with BF16, or FP16 on cards such as the T4.

## 星数曲线

```mermaid
xychart-beta
    title "riccont/crai 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f116fe9191fc` · [字段定义](../../DATASET.md)*
