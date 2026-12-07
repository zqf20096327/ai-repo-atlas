# openplan-labs/PythonPDDL

⭐ 37 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/openplan-labs/PythonPDDL) · [官网](https://openplan-labs.github.io/PythonPDDL/) · 组织维护

**纯 Python 的 PDDL 自动规划框架：解析、启发式与 14 种规划器**

零依赖的纯 Python PDDL 规划框架：手写解析器覆盖 STRIPS、ADL、数值流、持续动作等 20/24 个 requirement 标志，内置 14 种搜索规划器（BFS、A*、Dijkstra、IDA* 等）与 LM-cut、h_add 等启发式，附基准测试工具、CSV 导出与实时搜索可视化。核心仅用标准库，`[viz]`/`[learn]` 为可选扩展；支持可复现实例生成、学习型启发式训练，并提供 Pyodide 浏览器工作台。面向教学、研究与规划算法实现者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 14 种规划器与从经典到 SOTA 的启发式（含 LM-cut、h^m）
- PDDL 解析器覆盖 20/24 个 requirement 标志，不支持的按名拒绝
- observer 钩子记录搜索轨迹，可绘图、动画与实时终端仪表盘
- 7 种参数化可复现实例生成器，同 seed 输出逐字节一致

## 适用场景

- 在可读的 Python 中实现自己的规划算法并与已有规划器对比
- 教学场景中逐步追踪与回放搜索过程
- 生成带 seed 的难度阶梯实例做可复现基准实验
- 训练并调优基于已解实例的学习型启发式

## 场景标签

 · 领域:自动规划/经典 AI

## 证据(README 行号)

> L41: - 🔎 **14 planners**: BFS, DFS, Iterative Deepening, Dijkstra, Greedy Best-First,
> L25: That is the point of it: a framework you can **build on** to implement a planning

## 星数曲线

```mermaid
xychart-beta
    title "openplan-labs/PythonPDDL 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 36 --> 39
    line [38, 37, 37]
```

2026-11-07 38 → 2026-12-07 37（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c2956f648f89` · [字段定义](../../DATASET.md)*
