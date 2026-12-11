# KhaledAshrafH/Chinese-Checkers-AI-Game

⭐ 10 · Java · MIT · 推送 2026-12-05 · [GitHub](https://github.com/KhaledAshrafH/Chinese-Checkers-AI-Game) · 组织维护

**Java Swing 跳棋人机对弈游戏，AI 用 Minimax 搜索走子**

基于 Java Swing 的中国跳棋（六角星棋盘）人机对弈实现：AI 对手通过 Minimax 结合 Alpha-Beta 剪枝决定走子，以效用函数评估局面，支持按搜索深度区分的三档难度（Easy 1、Medium 3、Hard 5）。规则实现支持相邻移动、连跳与合法走子高亮；提供 Swing GUI 与控制台两个前端，用 javac 编译运行，附带 IntelliJ IDEA 工程文件。由五人团队开发，采用 MIT 许可。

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

- Minimax + Alpha-Beta 剪枝的 AI 对手
- 三档难度对应搜索深度 1/3/5
- 支持连跳、合法走子高亮
- Swing GUI 与控制台双前端

## 适用场景

- 和电脑对弈一局中国跳棋
- 学习对抗搜索与启发式评估的课堂示例
- 调整搜索深度体验不同难度的 AI

## 场景标签

 · 领域:游戏/AI 对弈

## 证据(README 行号)

> L5: This is a Java-based implementation of the Chinese Checkers game with a graphical user interface (GUI). The game all
> L23: - Alpha-Beta Pruning Algorithm: The AI opponent utilizes the Alpha-Beta Pruning algorithm to decide on its moves. T
> L28: - Difficulty Levels: The game supports different difficulty levels (Easy, Medium, Hard) characterized by the depth 

## 星数曲线

```mermaid
xychart-beta
    title "KhaledAshrafH/Chinese-Checkers-AI-Game 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `78587de721f8` · [字段定义](../../DATASET.md)*
