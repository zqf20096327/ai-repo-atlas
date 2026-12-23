# tinker495/JAxtar

⭐ 52 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tinker495/JAxtar) · 个人维护

**面向神经启发式搜索研究的纯 JAX GPU 批量 A* & Q* 求解器**

以纯 JAX 实现的图搜索库，提供 A*、双向 A*、迭代加深 A*、Beam Search 及基于学习 Q 值的 Q*、Bi-Q*、Q-Beam 等算法，全部经 JIT 编译并批量并行运行在 GPU 上。为解决 CPU-GPU 通信开销，内置 JAX 原生优先队列与可哈希状态哈希表（拆分为 Xtructure 库），谜题环境拆分至 PuXle 库，实现与具体谜题无关。支持在习得的潜在空间世界模型上执行搜索。安装依赖 uv，默认拉取 Linux jax[cuda]，CPU-only 与 TPU 需显式指定 group/extra。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种搜索算法（A*/Bi-A*/ID-A*/Beam/Q*/Bi-Q*/ID-Q*/Q-Beam 等）纯 JAX JIT 实现
- JAX 原生优先队列与哈希表（Xtructure）支持批量 push/pop 与并行查找
- 谜题无关实现，内置 Rubiks cube/Slide puzzle/Sokoban/Maze/TSP 等 14 种谜题
- 支持在 PuXle 世界模型的潜在空间上执行启发式搜索

## 适用场景

- 研究基于神经网络启发式的图搜索算法（A*/Q*）
- 在 GPU 上批量并行求解魔方、滑块、推箱子等谜题最优路径
- 在习得的世界模型潜在空间中做启发式搜索实验
- 复现 DeepcubeA 类神经启发式搜索研究时替代 CPU-GPU 混合流程

## 场景标签

 · 领域:机器学习研究/搜索算法

## 证据(README 行号)

> L5: JA xtar is a project with a JAX-native implementation of parallelizable a A\* & Q\* solver for neural heuristic sear
> L15: - **Q\***: Q* Search (A* with learned Q-values)
> L107: All benchmarks below were measured on an NVIDIA RTX 5090 hosted at vast.ai.

## 星数曲线

```mermaid
xychart-beta
    title "tinker495/JAxtar 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-24 52 → 2026-12-23 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ebc2245faee` · [字段定义](../../DATASET.md)*
