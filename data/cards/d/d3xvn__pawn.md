# d3xvn/pawn

⭐ 398 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/d3xvn/pawn) · [官网](https://d3xvn.com/pawn) · 个人维护

**0.94M 参数无搜索国际象棋 transformer，直接前向推理走子**

一个 0.94M 参数的 encoder-only transformer，每步棋单次前向传播即可选出走法，不依赖树搜索；在 DeepMind 10,000 题谜题集上按完整解法序列评分 74.6%。模型在单台 MacBook（M4 Pro）上用 MLX 训练约 10 小时，数据来自 Lichess 评估数据库的 Stockfish 评估。提供浏览器本地对弈 demo、谜题评分、与 Stockfish/Lc0/Maia 对战脚本，另有可选 PUCT 树搜索模式。运行要求 macOS Apple Silicon 与 uv。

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

- 单次前向传播走子，无树搜索，DeepMind 谜题集 74.6%
- 可选 PUCT 树搜索模式，256 节点谜题分升至 95.0%
- 含 GAB 几何注意力偏置的 encoder-only 架构与消融实验
- 在 MacBook（M4 Pro/MLX）上约 10 小时完成训练，权重约 2MB

## 适用场景

- 在浏览器本地与模型对弈国际象棋
- 复现无搜索棋类模型的训练与评测流程
- 研究小参数量 transformer 在棋类任务上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A **0.94M-parameter** chess transformer that plays without search: one forward pass per move,
> L7: **Play against Pawn in your browser**. The model runs locally on your device.
> L188: Requires macOS on Apple silicon (MLX), uv, and for matches and

## 星数曲线

```mermaid
xychart-beta
    title "d3xvn/pawn 星数(近 18 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 68 --> 428
    line [98, 299, 351, 359, 364, 376, 379, 380, 383, 387, 388, 390, 393, 394, 396, 397, 398, 398]
```

2026-12-07 98 → 2027-01-02 398（+300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0c730b6f5ba5` · [字段定义](../../DATASET.md)*
