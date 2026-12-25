# farilyaz/Stardust

⭐ 20 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**Rust 从零实现的 UCI 国际象棋引擎（NNUE 评估）**

Stardust 是用 Rust 从零编写的国际象棋引擎，单一代码库构建两个可执行文件：Stardust 使用手工规则并经自对弈调优的剪枝，StarWanderer 实验性地用学习到的走法剪枝网络替代手工剪枝。两者共享每侧 1024 神经元的 NNUE 评估网络，训练数据来自自对弈、Lichess 人间对局及 Leela Chess Zero 公开数据。引擎通过 UCI 协议接入棋类 GUI、python-chess、cutechess-cli，提供安装脚本、cargo 源码编译与 Releases 压缩包，MIT 许可。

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

- 一套源码构建两个引擎（stardust / starwanderer）
- NNUE 评估网络（每侧 1024 神经元），内嵌于单个可执行文件
- StarWanderer 用学习式走法剪枝网络替代手工剪枝（实验性）
- 支持 UCI 协议，可选 Hash/Threads/Ponder/SyzygyPath/UCI_Chess960 选项

## 适用场景

- 在棋类 GUI（Cute Chess、Arena、ChessBase 等）中接入 UCI 引擎对弈
- 用 cutechess-cli 或 python-chess 组织引擎对局测试
- 在浏览器本地对弈（cargo run -- serve）
- 研究学习式走法剪枝对搜索引擎的影响

## 场景标签

 · 领域:游戏/AI 引擎

## 证据(README 行号)

> L5:  A chess engine written from scratch in Rust.
> L15: Both use **the evaluator**, a neural network (NNUE, 1024 neurons per side) that scores each position and estimates 
> L62: Stardust speaks UCI, so any chess GUI or program can drive it. Its options are `Hash` (MB, default 256), `Threads`,

## 星数曲线

```mermaid
xychart-beta
    title "farilyaz/Stardust 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 21
    line [14, 15, 16, 18, 19, 20, 20]
```

2026-12-13 14 → 2026-12-25 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `81b178d206d2` · [字段定义](../../DATASET.md)*
