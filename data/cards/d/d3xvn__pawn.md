# d3xvn/pawn

⭐ 364 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/d3xvn/pawn) · [官网](https://d3xvn.com/pawn) · 个人维护

**0.94M 参数无搜索国际象棋 transformer，单次前向走子**

一个 0.94M 参数的 encoder-only transformer 国际象棋模型，每步仅一次前向传播，不做树搜索与前瞻，在 DeepMind 10,000 谜题基准上按完整解序匹配得到 74.6%。架构包含 64 格逐格 token 输入、8 层预归一化块、来自 Chessformer 的几何注意力偏置，以及 from/to 双线性走子头与胜负值头。在 MacBook（M4 Pro）上用 MLX 约 10 小时训练完成，数据来自 Lichess 评估数据库的 Stockfish 评估。模型只见当前局面，无法检测重复局面与五十步规则，兵总是升变为后。要求 macOS Apple silicon 并用 uv 运行。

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

- 单次前向走子，无树搜索与前瞻
- DeepMind 谜题基准 74.6%（10,000 题）
- MacBook M4 Pro 约 10 小时、2M 位置可复现训练
- 提供浏览器对弈 demo 与 Stockfish 对战脚本

## 适用场景

- 在浏览器中与该模型对弈国际象棋
- 对 Lichess 谜题集批量评分
- 复现小型无搜索棋类模型的训练与消融实验

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A **0.94M-parameter** chess transformer that plays without search: one forward pass per move,
> L110: Requires macOS on Apple silicon (MLX), uv, and for matches and

## 星数曲线

```mermaid
xychart-beta
    title "d3xvn/pawn 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 72 --> 385
    line [98, 299, 351, 359]
```

2026-12-07 98 → 2026-12-12 359（+261）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0363c1884222` · [字段定义](../../DATASET.md)*
