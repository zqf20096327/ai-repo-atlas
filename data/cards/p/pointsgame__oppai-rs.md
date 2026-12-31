# pointsgame/oppai-rs

⭐ 15 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/pointsgame/oppai-rs) · [官网](https://kropki.org) · 个人维护

**Points 棋盘游戏的 AI 对手，提供 UCT 与 Minimax 搜索**

为 points 棋类游戏实现的 AI 引擎，用 Rust 编写，提供两种最优走子搜索算法（UCT 与 Minimax），Minimax 含 PVS（NegaScout）与 MTD(f) 两种实现。支持 UCT 树跨手复用、Zobrist 哈希置换表、无锁多线程、基于 DFA 的模式搜索以及通用梯子求解器，按时间与复杂度控制计算。通过 iced 模块与玩家对弈；需安装 Rust 后用 cargo 编译运行，可用 target-cpu 标志获得性能提升。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UCT 与 Minimax（PVS/NegaScout、MTD(f)）两种搜索算法
- UCT 树复用与 Zobrist 哈希置换表
- Minimax 与 UCT 的无锁多线程支持
- 基于 DFA 的模式搜索与通用梯子求解器

## 适用场景

- 与 AI 对手玩 points 棋类游戏
- 研究对比 UCT 与 Minimax 在该棋类上的表现
- 以 Rust 实现作为棋类 AI 搜索算法的参考代码

## 场景标签

 · 领域:游戏/棋类 AI

## 证据(README 行号)

> L5: Oppai-rs (acronym for "OPen Points Artificial Intelligence") is an artificial
> L6: intelligence for the game of points.
> L8: You can play with it using iced module.
> L12: * Two algorithms for searching the optimal move: UCT, Minimax.

## 星数曲线

```mermaid
xychart-beta
    title "pointsgame/oppai-rs 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `74a69898b2cd` · [字段定义](../../DATASET.md)*
