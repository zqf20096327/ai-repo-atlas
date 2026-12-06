# tinker495/JAxtar

⭐ 52 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tinker495/JAxtar) · 个人维护

**面向神经启发式搜索研究的 GPU 批量并行 A*/Q* 求解库**

纯 JAX 实现的批量并行 A* 与 Q* 求解器，供神经启发式搜索研究使用。提供 10 种算法变体（A*、双向/迭代加深 A*、Beam Search、Q*、Bi-Q*、Q-Beam 等），全部 JIT 编译并在 GPU 上批量并行运行，避免 CPU-GPU 间通信开销。设计为 puzzle 无关，可处理任意定义了状态与动作空间的谜题；配套分离出的 Xtructure（JAX 哈希表与优先队列）与 PuXle（并行谜题环境与世界模型）两个库。安装采用 git clone + uv sync，Linux 默认含 jax[cuda]，支持 TPU extra。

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

- 10 种搜索算法变体：A*/Bi-A*/ID-A*/Beam/Q*/Bi-Q*/ID-Q*/Q-Beam
- JAX 原生优先队列与哈希表，全流程 JIT 编译
- Puzzle 无关实现，附带 Rubiks cube/Slidepuzzle/Sokoban/TSP 等谜题
- 支持神经启发式模型与世界模型的潜空间搜索

## 适用场景

- 研究基于神经启发式的 A*/Q* 图搜索算法
- 在 GPU 上批量并行求解魔方、滑块、Sokoban 等谜题最优路径
- 在学到的潜空间中用世界模型做启发式搜索
- 复现 DeepcubeA 类谜题求解实验

## 场景标签

`强化学习` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: # JA xtar : GPU-accelerated Batched parallel A\* & Q\* solver in pure JAX!
> L15: - **Q\***: Q* Search (A* with learned Q-values)
> L20: MCTS, or tree search, is used in many RL algorithmic techniques, starting with AlphaGo, but graph search (not tree 

## 星数曲线

```mermaid
xychart-beta
    title "tinker495/JAxtar 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-11-06 51 → 2026-12-06 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `967789c99821` · [字段定义](../../DATASET.md)*
