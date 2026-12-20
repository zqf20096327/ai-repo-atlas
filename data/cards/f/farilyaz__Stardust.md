# farilyaz/Stardust

⭐ 19 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/farilyaz/Stardust) · [官网](https://stardustchess.online) · 个人维护

**用 Rust 编写的自研国际象棋引擎（双神经网络）**

Stardust 是用 Rust 从零编写的国际象棋引擎，由两个神经网络协作：NNUE 评估器（每方 1024 神经元）为局面评分并估计自身误差；搜索价值网络对搜索树中的每一步决定加深、缩减或跳过，通过与更深搜索的对比学习。两者仅用 Stardust 自身对局训练，目标是在 3190 Elo 水平上击败 Stockfish 并进入等级分榜单。提供浏览器对弈页面与 UCI 引擎接入方式，训练可在 Kaggle 免费进行。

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

- NNUE 评估器与搜索价值网络双网络架构
- 仅使用引擎自身对局数据训练
- 可作为 UCI 引擎接入棋类 GUI，并提供浏览器对弈
- 提供 PAPER.md 研究文档与 Kaggle 免费训练指南

## 适用场景

- 在浏览器中直接与引擎对弈
- 将引擎接入 chess GUI 作为 UCI 对手
- 研究 NNUE 与搜索决策网络的训练方法

## 场景标签

 · 领域:游戏/AI 引擎

## 证据(README 行号)

> L5:  A chess engine written from scratch in Rust.
> L8: Stardust is two neural networks working together:

## 星数曲线

```mermaid
xychart-beta
    title "farilyaz/Stardust 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 18, 19, 19]
```

2026-12-13 14 → 2026-12-20 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `49b92e59fd32` · [字段定义](../../DATASET.md)*
