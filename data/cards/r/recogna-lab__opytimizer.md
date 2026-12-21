# recogna-lab/opytimizer

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/recogna-lab/opytimizer) · [官网](https://recogna-lab.github.io/opytimizer/) · 组织维护

**元启发式优化算法 Python 库：求解单/多目标优化问题**

Opytimizer 提供元启发式优化算法的 Python 实现，支持单目标与多目标问题。内置基准测试套件（经典函数、CEC 2022、ZDT、DTLZ、WFG、ZCAT），每个问题自带标准定义域与最优值/帕累托前沿。核心机制包括可组合的函数策略、自适应超启发式框架、多目标性能指标（HV/IGD/GD 等）以及可视化模块。实验可在 CPU（NumPy）或 GPU（CuPy）后端运行，整体以最小化为目标。兼容 Python 3.8+，以 pip 包形式分发，附示例目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持单目标与多目标优化，内置 CEC 2022、ZDT、DTLZ、WFG、ZCAT 基准套件
- 同一实验可在 NumPy（CPU）或 CuPy（GPU）后端运行
- 包含自适应超启发式框架，自动选择与生成优化策略
- 提供 HV、IGD、GD 等多目标性能指标与可视化模块

## 适用场景

- 为计算实验中的算法参数选择跑元启发式优化
- 在基准函数上复现或对比多目标优化实验
- 用 GPU 加速批量评估种群适应度

## 场景标签

 · 领域:优化算法/科研计算

## 证据(README 行号)

> L10: Did you ever reach a bottleneck in your computational experiments? Are you tired of selecting suitable parameters f
> L15: * Run the same experiments on CPU (NumPy) or GPU (CuPy);
> L79: This is why we are called Opytimizer. This is the heart of heuristics, where you can find a large number of meta-he

## 星数曲线

```mermaid
xychart-beta
    title "recogna-lab/opytimizer 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-22 26 → 2026-12-21 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d2cfeadfe119` · [字段定义](../../DATASET.md)*
