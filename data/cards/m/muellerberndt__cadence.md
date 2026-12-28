# muellerberndt/cadence

⭐ 688 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**面向研究者的生物启发出平衡神经网络 Python 库**

Cadence 是一个 Python 库，实现持续交互中学习的'平衡脑'：神经元相互弛豫至定点后产生动作，学习通过自由/受扰相位对比的局部可塑性完成，无反向传播；记忆先存入多头召回窗口再合并到突触权重。提供 Brain.compose 构建大脑、live 持续流学习、step 教师标签学习、grow/graft 扩展结构、imagine 私有想象等接口，可选递归观察者区域（System 2，实验性）。项目自称 alpha 研究软件；世界预测、局部修复等仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无反向传播的平衡对比局部学习（equilibrium propagation）
- 工作记忆+多头召回窗口的记忆机制，支持在线合并
- live 持续流学习与 step 教师标签学习两种交互循环
- 可选后端：Numba/SciPy 加速、MLX（Apple GPU）、PyTorch（NVIDIA GPU）、Pyodide/WebAssembly

## 适用场景

- 研究在线学习与局部可塑性机制
- 搭建在交互中持续学习的小型智能体
- 与反向传播循环网络做学习机制对比实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn during interaction. It draws on biological
> L136: `Brain.compose(inputs=4, actions=2, modules=(64, 32, 16))` builds reciprocal
> L201: - **The settling brain uses no backward pass through time.**

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 641 --> 692
    line [645, 646, 647, 648, 666, 668, 669, 677, 679, 681, 684, 688, 688]
```

2026-11-29 645 → 2026-12-28 688（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8cd02cf8505b` · [字段定义](../../DATASET.md)*
