# tinker495/JAxtar

⭐ 52 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/tinker495/JAxtar) · 个人维护

**面向神经启发式搜索研究的 GPU 批量并行 A*/Q* JAX 求解器**

以纯 JAX 实现的可并行化 A* 与 Q* 求解库，面向使用神经启发式（heuristic/Q 函数）做图搜索的研究者。提供 10 种搜索算法变体（A*、双向 A*、ID-A*、Beam、Q*、Q-Beam 等），全部可 JIT 编译并批量并行运行在 GPU 上，自研 JAX 兼容的优先队列与哈希表组件（Xtructure），谜题实现独立为 PuXle 库。安装采用 git clone + uv sync，Linux 默认包含 jax[cuda] 与 wandb/aim 等训练日志后端，提供 CLI 与 Colab 示例。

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

- 10 种搜索算法变体：A*/Bi-A*/ID-A*/Beam/Q*/Bi-Q*/ID-Q*/Q-Beam 等
- 纯 JAX 实现，含 JIT 可编译的优先队列与哈希表（Xtructure）
- 谜题无关（puzzle-agnostic）设计，内置 Rubiks Cube/Slidepuzzle/Sokoban/TSP 等 10+ 谜题
- 注册 PuXle 世界模型，可在学习到的隐空间执行 A* 与 Q* 搜索

## 适用场景

- 在 GPU 上批量并行运行带神经启发式的 A*/Q* 搜索
- 为谜题求解（魔方、华容道、推箱子等）训练与评估神经启发式模型
- 在隐空间世界模型中做启发式搜索实验
- 复现/扩展 DeepcubeA 类神经启发式搜索研究

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: # JA xtar : GPU-accelerated Batched parallel A\* & Q\* solver in pure JAX!
> L5: JA xtar is a project with a JAX-native implementation of parallelizable a A\* & Q\* solver for neural heuristic sear
> L55: - a fully JIT-compiled A\* & Q\* algorithm for puzzles

## 星数曲线

```mermaid
xychart-beta
    title "tinker495/JAxtar 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-12-02"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-10-30 51 → 2026-12-02 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3f408984f5ba` · [字段定义](../../DATASET.md)*
