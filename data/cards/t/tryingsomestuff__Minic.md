# tryingsomestuff/Minic

⭐ 141 · C++ · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/tryingsomestuff/Minic) · 个人维护

**学习型国际象棋引擎：无 GUI，支持 UCI/CECP 协议**

作者用于学习棋类编程与现代 C++ 的国际象棋引擎，无图形界面，兼容 UCI 与 CECP(xboard) 协议，可接入 Cutechess、Arena、Banksia 等 GUI 使用。采用 NNUE 评估，自 3.00 起使用改编自 Seer 的实现，不再兼容 Stockfish 网络；训练工具为独立 Python 程序，网络文件发布在独立仓库。README 提供强度测试数据、线程扩展性与 AVX2 向量化性能说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 UCI 与 CECP(xboard) 协议，可接入常见棋类 GUI
- 使用 NNUE 评估，网络文件发布于独立仓库 NNUE-Nets
- 支持多线程，README 提供最多 250 线程的速度测试数据
- 提供 random-mover 级别与 HCE 评估参数调节

## 适用场景

- 在 Cutechess/Arena 等 GUI 中对弈或跑引擎赛
- 学习棋类引擎编程与 NNUE 训练流程
- 在多核服务器上做引擎性能测试

## 场景标签

 · 领域:游戏/棋类 AI

## 证据(README 行号)

> L2: Minic is a chess engine I'm developing to learn about chess programming and modern C++ (please see this lovely wiki 
> L4: Minic has no graphical interface (GUI) but is compatible with both the CECP (xboard) and UCI protocols, so you can u
> L52: #### NNUE from release 3.00 (initially from Seer implementation)

## 星数曲线

```mermaid
xychart-beta
    title "tryingsomestuff/Minic 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 137 --> 142
    line [139, 138, 139, 140, 141, 141]
```

2026-12-02 139 → 2026-12-31 141（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a3d83c35f7a6` · [字段定义](../../DATASET.md)*
