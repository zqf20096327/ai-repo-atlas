# perazz/fortran-lapack

⭐ 43 · Fortran · BSD-3-Clause · 推送 2026-11-08 · [GitHub](https://github.com/perazz/fortran-lapack) · [官网](https://perazz.github.io/fortran-lapack/) · 个人维护

**Fortran 开发者的高层线性代数库，API 类 NumPy/SciPy**

面向 Modern Fortran 的线性代数库，为 real/complex 参数提供与精度无关的高层 API，风格对齐 NumPy/SciPy，底层基于 Reference-LAPACK 的 Modern Fortran 实现。支持 sp/dp/qp/xdp 多种精度，fpm 用户通过 feature 按需裁剪构建。程序集提供 chol/cholesky、eig/eigh/eigvals 等分解与求值接口，子程序为 pure 并支持可选 err 错误状态返回。其完整标准化版本已并入 Fortran Standard Library（stdlib），本仓库保留作为紧凑独立实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- precision-agnostic API，支持 32/64/128 位及 80 位扩展精度（fpm feature 按需构建）
- 提供 Cholesky 分解、标准/广义特征值分解、特征值计算等接口
- 子程序为 pure，可选 err 参数返回错误状态而非 error stop
- 完整标准化实现已并入 Fortran Standard Library，本仓库为紧凑独立版本

## 适用场景

- 在 Fortran 项目中做矩阵分解与特征值计算
- 需要四精度/扩展精度线性代数运算的数值程序
- 希望用类 NumPy 风格 API 替代直接调用底层 LAPACK 例程

## 场景标签

 · 领域:科学计算/数值线性代数

## 证据(README 行号)

> L2: This package provides precision-agnostic, high-level linear algebra APIs for `real` and `complex` arguments in Moder
> L4: A full and standardized implementation of the present library has been integrated into the Fortran Standard Library,
> L101: - The function is based on LAPACK's POTRF routines.

## 星数曲线

```mermaid
xychart-beta
    title "perazz/fortran-lapack 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-20", "2026-12-01"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-10-29 42 → 2026-12-01 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d63530ddcfb7` · [字段定义](../../DATASET.md)*
