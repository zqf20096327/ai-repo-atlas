# farilyaz/Stardust

⭐ 22 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**Rust 编写的开源国际象棋引擎，NNUE 评估走子**

一个用 Rust 从零编写的国际象棋引擎，遵循 UCI 协议，可被任意棋类 GUI 或 python-chess 驱动。同一份代码构建两个引擎：Stardust 使用手工规则剪枝，StarWanderer 以学习型走子剪枝网络替换（实验性）。评估器为每方 1024 神经元的 NNUE 网络，训练数据来自自我对弈、Lichess 人类对局及 Leela Chess Zero 公开数据。安装方式包括脚本、cargo 源码编译和 Releases 压缩包，网络内置于可执行文件中，支持 Syzygy 残局库与 Chess960。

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

- 单代码库构建两个引擎：手工剪枝版与学习型走子剪枝实验版
- NNUE 评估网络（每方 1024 神经元）内置于单个可执行文件
- 支持 UCI 协议、Syzygy 残局表与 Chess960
- 通过浏览器界面在本地 8080 端口游玩

## 适用场景

- 在 Cute Chess、Arena 等 GUI 中作为 UCI 引擎对弈
- 用 python-chess 或 cutechess-cli 做引擎自动化对局测试
- 在浏览器中与引擎本地对弈
- 研究学习型走子剪枝对搜索的影响

## 场景标签

 · 领域:游戏/棋类引擎

## 证据(README 行号)

> L5:  A chess engine written from scratch in Rust.
> L15: Both use **the evaluator**, a neural network (NNUE, 1024 neurons per side) that scores each position and estimates 
> L73: Stardust speaks UCI, so any chess GUI or program can drive it. Its options are `Hash` (MB, default 256), `Threads`,

## 星数曲线

```mermaid
xychart-beta
    title "farilyaz/Stardust 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 13 --> 23
    line [14, 15, 16, 18, 19, 20, 21, 22]
```

2026-12-13 14 → 2026-12-28 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `46f1d4692768` · [字段定义](../../DATASET.md)*
