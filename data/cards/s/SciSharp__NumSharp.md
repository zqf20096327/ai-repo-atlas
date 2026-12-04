# SciSharp/NumSharp

⭐ 1,487 · C# · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/SciSharp/NumSharp) · [官网](https://scisharp.github.io/NumSharp/) · 组织维护

**给 .NET 开发者的 NumPy 风格多维数组计算库**

面向 C#/F# 的原生 .NET 数值数组库，API 对齐 NumPy 2.x（宣称覆盖 559 个 API 中的 538 个）。核心机制：NDArray 提供形状/步长/视图语义、无重复值物化的广播、15 种 dtype 感知运算，运行时 IL 生成与 SIMD CPU 加速、NDExpr 融合表达式一次遍历求值；np.linalg 经 OpenBLAS 互操作实现。通过 pythonnet 与 NumPy/PyTorch/pandas 等库共享内存互操作。不内嵌 CPython；需完整 CPython NumPy 时作者指向 Numpy.NET。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NDArray：形状/步长/偏移/视图语义，支持 C/Fortran 内存布局
- 覆盖 NumPy 2.x 目录 538/559 个 API，含 linalg、FFT、多项式、einsum
- 运行时 IL 生成与 SIMD 加速，NDExpr 融合表达式免临时数组
- 经 pythonnet 与 Python/.NET/原生库零拷贝互操作

## 适用场景

- 在 C# 项目中使用 NumPy 风格的数组编程模型
- 为 .NET 机器学习基础设施提供张量运算底座
- 替代在 .NET 中嵌入 CPython 运行 NumPy 的做法

## 场景标签

 · 领域:科学计算/数值计算库

## 证据(README 行号)

> L16:  NumSharp is a native .NET array library with a NumPy-shaped API: <code>NDArray</code>,
> L26: CPython. It is intended for scientific computing, numerical utilities, machine
> L65: - **96% of NumPy 2.x** - 538 of the 559 APIs in NumPy 2.5.4's catalog: creation, manipulation,

## 星数曲线

```mermaid
xychart-beta
    title "SciSharp/NumSharp 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1481 --> 1488
    line [1482, 1483, 1482, 1484, 1483, 1482, 1483, 1484, 1485, 1487, 1487]
```

2026-11-01 1,482 → 2026-12-04 1,487（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cdc36e65b03c` · [字段定义](../../DATASET.md)*
