# d3xvn/pawn

⭐ 364 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/d3xvn/pawn) · [官网](https://d3xvn.com/pawn) · 个人维护

**0.94M 参数国际象棋 transformer，无搜索单次前向直接走子**

一个从零训练的国际象棋 transformer，每步仅一次前向传播，不使用树搜索或前瞻；在 DeepMind 的 10,000 局谜题基准上按精确序列匹配解决 74.6%。模型为 encoder-only 架构（8 层、宽度 96、含来自 Chessformer 的几何注意力偏置），另提供可选的 PUCT 树搜索模式，谜题解决率随节点数提升至 95.0%。训练数据来自 Lichess 评估数据库的 Stockfish 评估，在单台 MacBook（M4 Pro）上用 MLX 训练约 10 小时。运行要求 macOS Apple silicon 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无搜索单次前向走子，DeepMind 10,000 谜题基准解决 74.6%
- 可选 PUCT 树搜索模式（pawn/search.py），256 节点时解决率 95.0%
- 单台 MacBook（M4 Pro）用 MLX 训练约 10 小时，最终权重约 2MB
- 提供浏览器本地对弈 demo、谜题评分与对 Stockfish/Lc0/Maia 的对弈脚本

## 适用场景

- 在浏览器本地与该模型对弈国际象棋
- 复现无搜索象棋模型的训练与评估流程
- 对 Stockfish、Lc0、Maia 等引擎跑对弈并估计 Elo

## 场景标签

 · 领域:游戏 AI/模型实现

## 证据(README 行号)

> L3: A **0.94M-parameter** chess transformer that plays without search: one forward pass per move,
> L186: Requires macOS on Apple silicon (MLX), uv, and for matches and

## 星数曲线

```mermaid
xychart-beta
    title "d3xvn/pawn 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 72 --> 390
    line [98, 299, 351, 359, 364]
```

2026-12-07 98 → 2026-12-13 364（+266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0cf064449598` · [字段定义](../../DATASET.md)*
