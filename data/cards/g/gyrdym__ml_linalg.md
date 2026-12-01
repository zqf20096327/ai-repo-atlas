# gyrdym/ml_linalg

⭐ 88 · Dart · BSD-2-Clause · 推送 2026-11-26 · [GitHub](https://github.com/gyrdym/ml_linalg) · 个人维护

**面向 Dart 数据科学的 SIMD 向量/统计计算库**

基于 Dart SIMD 数据类型（Float32x4/Float64x2）实现的向量和统计计算库，通过 pub 包分发。提供 Vector 工厂创建 Float32x4Vector 与 Float64x2Vector 两种向量类，默认 float32 dtype；支持向量加减乘除、欧氏/曼哈顿范数、均值、中位数、求和、求积、逐元素幂与 exp、点积等操作，并提供 MutableVector 可变副本用于原地操作。README 附带 benchmark 目录供比较常规 List 与向量的逐元素求和耗时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Float32x4/Float64x2 SIMD 数据类型的向量实现
- 支持范数、均值、中位数、点积等统计与线性代数操作
- 提供 MutableVector 原地操作且不改变源向量
- benchmark 目录提供常规 List 与 SIMD 向量的性能对照

## 适用场景

- 在 Dart 项目中进行向量与矩阵计算
- 实现需要 SIMD 加速逐元素运算的算法
- 计算欧氏范数、均值、中位数等统计量

## 场景标签

 · 领域:科学计算/基础库

## 证据(README 行号)

> L4: **SIMD-based linear algebra and statistics for data science with Dart**
> L13: Vectors and matrices are practical tools in real-life applications, such as machine learning algorithms. These sign
> L19: architecture served as inspiration for creating this library.

## 星数曲线

```mermaid
xychart-beta
    title "gyrdym/ml_linalg 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-10-29 88 → 2026-12-01 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `f058a0771a60` · [字段定义](../../DATASET.md)*
