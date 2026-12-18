# SciSharp/NumSharp

⭐ 1,487 · C# · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/SciSharp/NumSharp) · [官网](https://scisharp.github.io/NumSharp/) · 组织维护

**给 .NET 开发者的 NumPy 兼容数组计算库**

原生 .NET 实现的 NumPy 形状 API 数组库：提供 NDArray、广播、切片视图、dtype 感知的 np.* 函数与无托管存储，通过运行时 IL 生成与 SIMD CPU 加速执行数值计算，兼容目标为 NumPy 2.x（覆盖 559 个 API 中的 538 个）。面向 C#/F# 开发者，用于科学计算、数值工具与机器学习基础设施，无需嵌入 CPython。通过 NuGet 安装，CI 覆盖 net8.0/net10.0 三平台。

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

- 兼容 NumPy 2.x API：559 个 API 覆盖 538 个（96%）
- 运行时 IL 生成与 SIMD CPU 加速内核
- 与 Python/.NET/原生库的互操作桥接（PyTorch、pandas、OpenBLAS 等）
- 发布基准测试仪表盘与 API 覆盖率地图

## 适用场景

- 在 C#/F# 项目中使用 NumPy 风格数组运算而不嵌入 Python
- 为 .NET 机器学习项目提供数值基础设施
- 用 C# 逐行复现 Python 数值代码（如 microgpt 示例）

## 场景标签

 · 领域:科学计算/数值库

## 证据(README 行号)

> L16:  NumSharp is a native .NET array library with a NumPy-shaped API: <code>NDArray</code>,
> L26: CPython. It is intended for scientific computing, numerical utilities, machine
> L27: learning infrastructure, and projects that want NumPy-style array operations in

## 星数曲线

```mermaid
xychart-beta
    title "SciSharp/NumSharp 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-18"]
    y-axis "stars" 1481 --> 1488
    line [1483, 1482, 1483, 1484, 1485, 1487, 1486, 1487, 1487]
```

2026-11-19 1,483 → 2026-12-18 1,487（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e5365d7e5091` · [字段定义](../../DATASET.md)*
