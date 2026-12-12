# arianahejazyan/Athena

⭐ 32 · C++ · MIT · 推送 2026-11-11 · [GitHub](https://github.com/arianahejazyan/Athena) · 个人维护

**UCI 兼容的四人国际象棋引擎**

用 C++ 编写的四人国际象棋（4PC）引擎，遵循 UCI 协议，支持所有标准 UCI 命令（uci/isready/position/go 等）。采用 256-bit bitboard 棋盘表示，搜索实现 Negamax、Alpha-Beta 剪枝与迭代加深，评估为子力计数；走法生成器基准约 120 Mnps，并附带 perft 性能测试工具。支持 modern/classic 两种棋盘开局变体，从源码用 CMake 构建，运行交互式 CLI。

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

- UCI 协议兼容，支持全部标准 UCI 命令
- 256-bit bitboard 棋盘表示与约 120 Mnps 走法生成
- Negamax + Alpha-Beta 剪枝 + 迭代加深搜索
- 支持 modern/classic 两种四人棋开局变体

## 适用场景

- 接入支持 UCI 协议的棋类 GUI 对弈四人国际象棋
- 运行 perft 基准测试走法生成性能
- 作为四人棋引擎开发的参考实现

## 场景标签

 · 领域:游戏/棋类引擎

## 证据(README 行号)

> L5:  A UCI-compatible four-player chess engine
> L33: Athena is a UCI-compatible chess engine and supports all standard UCI commands.
> L65: - UCI protocol

## 星数曲线

```mermaid
xychart-beta
    title "arianahejazyan/Athena 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-13 32 → 2026-12-12 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a38966b845d9` · [字段定义](../../DATASET.md)*
