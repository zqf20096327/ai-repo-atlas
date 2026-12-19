# tinker495/JAxtar

⭐ 52 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tinker495/JAxtar) · 个人维护

**研究者用纯 JAX 实现的 GPU 批量并行 A*/Q* 神经启发式搜索求解库**

以纯 JAX 实现的批量并行 A* 与 Q* 求解器，面向神经启发式搜索研究，受 Google DeepMind mctx 启发。提供 A*、双向 A*、ID-A*、Beam、Q*、Bi-Q*、Q-Beam 等 10 种算法，全部 JIT 编译并在 GPU 上并行执行；内置 JAX 原生优先队列与哈希表组件（Xtructure），谜题环境拆分至 PuXle 库，与神经网络启发式/Q 函数 JIT 集成。Linux 安装默认含 jax[cuda] 与训练日志后端，TPU 需额外 extra。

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

- 10 种搜索算法（A*/Bi-A*/ID-A*/Beam/Q*/Bi-Q*/ID-Q*/Q-Beam）的纯 JAX 实现
- JAX 原生优先队列与哈希表组件 Xtructure，支持批量 push/pop 与并行查找
- 谜题无关设计，内置魔方、滑块、推箱子等 10+ 种谜题
- 提供 CLI（tyro）与 Colab 示例，支持 vmapped 批量搜索

## 适用场景

- 研究神经启发式引导的图搜索求解算法
- 在 GPU 上批量并行求解谜题的最优路径
- 在学到的潜空间世界模型中运行 A*/Q* 搜索
- 复现 DeepcubeA 类谜题求解实验流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: # JA xtar : GPU-accelerated Batched parallel A\* & Q\* solver in pure JAX!
> L5: JA xtar is a project with a JAX-native implementation of parallelizable a A\* & Q\* solver for neural heuristic sear
> L15: - **Q\***: Q* Search (A* with learned Q-values)

## 星数曲线

```mermaid
xychart-beta
    title "tinker495/JAxtar 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-20 52 → 2026-12-19 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8483f7211366` · [字段定义](../../DATASET.md)*
