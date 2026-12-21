# muellerberndt/cadence

⭐ 681 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/muellerberndt/cadence) · [官网](https://cadence.floatingpragma.ai/) · 个人维护

**给研究者的生物学启发在线学习神经网络 Python 库**

Cadence 是一个 Python 库，实现持续运行的平衡态神经网络：神经元相互驱使至状态收敛（settle）后输出动作，学习采用自由相与推动相之间的局部对比更新，无反向传播、无冻结权重；记忆先存入多头 recall 窗口，再 consolidation 进突触权重。通过 pip 安装（cadence-net），需 Python 3.11+ 与 NumPy，可选 Numba/SciPy、MLX 或 PyTorch 加速后端。README 明确其为 alpha 阶段研究软件，System 2 递归区域为实验性。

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

- 局部可塑性在线学习，无反向传播与时间回传
- 平衡态收敛机制：自由相与推动相的对比作为学习信号
- recall 记忆窗口与 consolidation 进突触权重
- 可选后端：Numba/SciPy、Apple MLX、NVIDIA PyTorch、Pyodide/WebAssembly

## 适用场景

- 研究平衡传播与局部学习规则的机制
- 在连续交互流中训练带记忆与奖励的智能体
- 在生命过程中测试习得、保持与恢复

## 场景标签

 · 领域:机器学习/神经网络研究

## 证据(README 行号)

> L12: Cadence is a Python library for brains that learn during interaction. It draws on biological
> L33: The neurons drive each other until the state meets the settling tolerance. The brain chooses
> L227: |Hardware|GPU tensors|NumPy float64 on the CPU, with Numba where installed; a new brain takes a CUDA (torch) or Ap

## 星数曲线

```mermaid
xychart-beta
    title "muellerberndt/cadence 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 640 --> 684
    line [643, 644, 643, 645, 646, 647, 648, 666, 668, 669, 677, 679, 681, 681]
```

2026-11-22 643 → 2026-12-21 681（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `44667c27b79f` · [字段定义](../../DATASET.md)*
