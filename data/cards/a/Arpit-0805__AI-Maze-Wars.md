# Arpit-0805/AI-Maze-Wars

⭐ 3 · Python · 推送 2026-12-02 · [GitHub](https://github.com/Arpit-0805/AI-Maze-Wars) · 个人维护

**人机实时寻路竞技游戏：与 BFS/A* 对手抢夺能量核心**

基于 Python 与 Pygame 的 2D 俯视寻路竞技游戏，源自课程 hackathon 项目。玩家在程序生成迷宫中与自主 AI 对手实时竞争，按难度分三阶段：BFS 最短路、带曼哈顿启发式的 A*、混合目标型+反射型 Agent（A* 动态重规划与危险代价惩罚）。提供 [V] 键实时搜索树可视化、递归回溯迷宫生成（BFS 校验可达性），以及 --benchmark 模式用 NumPy 统计并用 Matplotlib 输出 BFS 与 A* 的 20 迷宫对比图。提供 Windows 一键脚本、PowerShell 手动流程与 Linux/macOS 脚本，附 unittest 测试与四人分工建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段渐进 AI：BFS → 曼哈顿 A* → 混合目标型+反射型 Agent
- [V] 键实时显示已探索格、规划轨迹与目标锁定
- --benchmark 模式生成 BFS vs A* 的 Matplotlib 对比图
- 递归回溯生成迷宫并用 BFS 校验可达性，零外部图片依赖

## 适用场景

- 和 AI 对手实时比拼收集能量核心并逃出迷宫
- 可视化观察 A*/BFS 的搜索过程帮助理解算法
- 运行基准模式对比 BFS 与 A* 的性能差异

## 场景标签

 · 领域:游戏/算法教学

## 证据(README 行号)

> L3: A 2D top-down sci-fi strategy and pathfinding game built in Python and Pygame for a college **Artificial Intelligenc
> L8:  - **Stage 1 (Easy):** Breadth-First Search (`BFS`) for shortest unweighted paths.

## 星数曲线

```mermaid
xychart-beta
    title "Arpit-0805/AI-Maze-Wars 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `a71128f13c57` · [字段定义](../../DATASET.md)*
