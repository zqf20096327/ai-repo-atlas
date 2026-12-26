# farilyaz/Stardust

⭐ 20 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**Rust 编写的 UCI 国际象棋引擎（NNUE 评估，双引擎同源）**

用 Rust 从零编写的国际象棋引擎，同一代码库产出两个可执行文件：Stardust 用手写剪枝规则（经自对弈调参），StarWanderer 将手写剪枝替换为学习得到的走法剪枝网络（实验性，作者声明目前较弱）。两者共享一个 NNUE 神经网络评估器（每方 1024 神经元），训练数据来自引擎自对弈、Lichess 人类对局及 Leela Chess Zero 公开数据，不使用 Stockfish 评估值。引擎以单一可执行文件分发、内嵌网络，讲 UCI 协议，可被任意棋类 GUI 或 python-chess 驱动，支持 Syzygy 残局库与 Chess960。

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

- 一个代码库构建两个引擎：手写剪枝 Stardust 与学习剪枝 StarWanderer
- NNUE 评估器（每方 1024 神经元）内嵌于可执行文件
- 讲 UCI 协议，支持 Hash/Threads/Ponder/SyzygyPath/UCI_Chess960 选项
- 提供 install.sh 脚本安装、cargo 源码构建与浏览器对弈页面

## 适用场景

- 在棋类 GUI（Cute Chess、Arena、ChessBase 等）中作为 UCI 引擎对弈
- 用 python-chess 或 cutechess-cli 编程驱动与赛制对局
- 研究学习型走法剪枝网络在搜索中的实验效果

## 场景标签

 · 领域:游戏/棋类引擎

## 证据(README 行号)

> L5:  A chess engine written from scratch in Rust.
> L15: Both use **the evaluator**, a neural network (NNUE, 1024 neurons per side) that scores each position and estimates 
> L62: Stardust speaks UCI, so any chess GUI or program can drive it. Its options are `Hash` (MB, default 256), `Threads`,

## 星数曲线

```mermaid
xychart-beta
    title "farilyaz/Stardust 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 13 --> 21
    line [14, 15, 16, 18, 19, 20, 20]
```

2026-12-13 14 → 2026-12-26 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a79772a45dfd` · [字段定义](../../DATASET.md)*
