# TahaKhanM/AIChessathon

⭐ 10 · Python · GPL-3.0 · 推送 2026-09-27 · [GitHub](https://github.com/TahaKhanM/AIChessathon) · 个人维护

**面向单核 2GB CPU 约束的国际象棋引擎与训练管线**

AIChessathon 比赛作品（约 500 队中第二名）的公开整理版。引擎以 Numba 编译的位棋盘搜索器（迭代加深 PVS、置换表、静态裁剪等）结合自训的 K16×768 NNUE 整数评估器，训练管线含教师引擎标注数据与 Lichess 公开评估、量化感知训练，并包含时间/内存管理与整包级基准验证。仓库为整理后的参考实现，不含比赛权重；克隆后可直接运行经典评估器，神经运行时需显式提供模型工件。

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

- Numba 编译的位棋盘搜索：迭代加深 PVS、置换表、null-move/LMR 等选择性裁剪
- K16×768 NNUE 评估器，运行时整数累加器与增量更新
- 约十亿级记录的量化感知训练管线（自生成数据 + Lichess CC0 评估库）
- 按比赛时钟与目标 CPU 做整包级可复现基准

## 适用场景

- 在低资源 CPU 约束下研究棋类引擎搜索与 NNUE 评估
- 学习量化感知训练与整数推理管线的实现
- 复现引擎对局基准与搜索优化实验

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: By v4, the engine combined a custom Numba-compiled bitboard searcher with an incrementally updated NNUE-style evalu
> L23: |Search|Iterative-deepening PVS / alpha-beta with aspiration, quiescence, transposition-table reuse and selective p

## 星数曲线

```mermaid
xychart-beta
    title "TahaKhanM/AIChessathon 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-02", "2026-12-09"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-09 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `05d4ab13d535` · [字段定义](../../DATASET.md)*
