# tjamescouch/sel

⭐ 11 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tjamescouch/sel) · 个人维护

**让开发者以数学写法表达优化与机器学习程序的 DSL**

SEL（Selection Calculus）是一门小型语言，程序以声明式写出"选择什么"（argmin），用 `via` 行指定求解方式，每个答案以 witness 形式返回数值、目标值、求解方法与收敛证据。运行于 JAX，可编译为独立 JAX Python 文件（经 jax.export 导出 StableHLO），也可经 sel2rtl 编译为定点 Verilog（含 z3 溢出证明）。示例覆盖最小二乘、k-means、softmax attention、DPO、极小曲面 PDE 等，每个示例带独立参照（numpy/scipy/RK45）的差分测试。Python 3.10+，从 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式优化语言：程序即数学表达式，答案以 witness 返回收敛证据
- 可编译为独立 JAX 代码并导出 StableHLO，编译与解释结果一致到机器精度
- sel2rtl 可编译为定点 Verilog，支持训练后烘焙与在线学习两种模式
- 示例均带独立参照差分测试（numpy/scipy/RK45/闭式解）

## 适用场景

- 用一行数学写法表达并求解最小二乘、k-means 等优化问题
- 以 argmin 形式写完整训练程序（bigram/MLP/transformer）
- 把已求解的选择编译成硬件 Verilog 数据通路
- 为 PDE、成像、控制等计算物理问题写可微优化程序

## 场景标签

 · 领域:编程语言/科学计算与机器学习

## 证据(README 行号)

> L3: A small language in which optimisation and machine-learning programs are
> L7: it. Runs on JAX; compiles to standalone JAX. Python 3.10+.

## 星数曲线

```mermaid
xychart-beta
    title "tjamescouch/sel 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 12
    line [4, 6, 9, 10, 11, 11]
```

2026-12-20 4 → 2027-01-01 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `867a0b46cf80` · [字段定义](../../DATASET.md)*
