# farilyaz/Stardust

⭐ 51 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**Rust 编写的 UCI 国际象棋引擎，用神经网络评估局面**

用 Rust 从零编写的 UCI 象棋引擎，采用 alpha-beta 搜索配合自研神经网络评估局面（输出优劣与置信度，不确定处加深搜索）。v5 在 1000 亿局面数据上训练。提供 Windows/Linux 预编译下载、macOS/Linux 安装脚本与 cargo 源码编译；支持 UCI 选项（Hash、MultiPV、Syzygy 残局库、Chess960 等）、终端棋盘、局面分析、PGN 复盘、对赛工具，并可通过 python-chess 或 cutechess-cli 调用，还可本地运行网页版。训练数据来自 Leela Chess Zero 公开数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- alpha-beta 搜索 + 自研神经网络评估（优劣与置信度双输出）
- UCI 协议接入，支持 Syzygy 残局库、MultiPV、Chess960 等选项
- 提供终端对弈、局面分析、PGN 复盘与引擎对赛子命令
- 内置网页服务（cargo run --release -- serve）可浏览器对弈

## 适用场景

- 在棋类 GUI（Cute Chess/Arena 等）中接入引擎对弈
- 分析局面、复盘棋谱找出失误
- 用 python-chess 或 cutechess-cli 组织引擎对赛

## 场景标签

 · 领域:游戏/棋类引擎

## 证据(README 行号)

> L5: A free and strong UCI chess engine, written from scratch in Rust.
> L26: Stardust looks ahead with an alpha–beta search and judges positions with its own neural network. The network gives 

## 星数曲线

```mermaid
xychart-beta
    title "farilyaz/Stardust 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 60
    line [14, 15, 16, 18, 19, 20, 21, 22, 56, 51, 51]
```

2026-12-13 14 → 2027-01-02 51（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `58623855821a` · [字段定义](../../DATASET.md)*
