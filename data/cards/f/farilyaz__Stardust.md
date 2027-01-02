# farilyaz/Stardust

⭐ 51 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**开源 UCI 国际象棋引擎：神经网络评估+alpha-beta 搜索下棋**

用 Rust 从零编写的 UCI 协议国际象棋引擎：alpha-beta 搜索配合自有神经网络（NNUE）评估局面，输出胜方与置信度并在不确定处加深搜索，v5 在 1000 亿局面数据上训练。本身无棋盘界面，需接入 Cute Chess、Arena 等 GUI 使用，支持 Syzygy 残局库、Chess960、MultiPV 等 UCI 选项；可用 python-chess 或 cutechess-cli 调用，也可本地运行自带网页版。训练数据来自 Leela Chess Zero 公开数据，声明未使用 Stockfish 评估。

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

- NNUE 神经网络评估+alpha-beta 搜索，带内置网络文件
- 标准 UCI 引擎，支持 Syzygy 残局库、Chess960、MultiPV、Ponder
- 提供 Windows/Linux 下载、curl 安装脚本与 cargo 源码安装
- 支持 python-chess 与 cutechess-cli 调用及对局

## 适用场景

- 在棋类 GUI 中添加引擎进行人机对弈
- 用 python-chess 编程调用引擎分析局面
- 用 cutechess-cli 与其他引擎做自动化对局测试

## 场景标签

 · 领域:游戏/棋类 AI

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `029bc5c42c1f` · [字段定义](../../DATASET.md)*
