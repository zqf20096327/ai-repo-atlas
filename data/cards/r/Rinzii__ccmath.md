# Rinzii/ccmath

⭐ 103 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Rinzii/ccmath) · [官网](https://ccmath.readthedocs.io/) · 个人维护

**面向 C++ 开发者的 constexpr 数学库：替代 <cmath> 支持编译期计算**

仅头文件的 C++17 及以上 <cmath> 替代库，API 仿照标准库，函数在编译期与运行时自行实现、不调用系统数学函数。支持 AVX2/SSE2/NEON SIMD 及运行时 CPU 检测，提供跨平台位级一致的确定性模式，以四种舍入模式的正确舍入为目标，并对照 MPFR 与标准库做精度验证。通过复制头文件、CMake、MSBuild、Meson、Premake、Bazel 等方式接入，支持 Windows/Linux/macOS 及多种模拟平台。采用 Apache-2.0 WITH LLVM-exception 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 头文件式 constexpr 库，复制 include/ccmath 即可使用，无需配置步骤
- 编译期与运行时双路径实现，不调用系统数学函数
- SIMD（AVX2/SSE2/NEON）支持与可选运行时 CPU 检测
- 确定性模式实现跨平台位级相同的 float/double 结果

## 适用场景

- 在 C++ 项目中做编译期数学常量计算与 static_assert 验证
- 需要跨平台数值结果一致的 HPC/科学计算工程
- 嵌入式或多平台项目中替换 <cmath> 的可移植数学函数

## 场景标签

 · 领域:软件开发/数值计算基础库

## 证据(README 行号)

> L11: CCMath is a header-only, `constexpr` drop-in replacement for the C++ standard mathematics library (`<cmath>`), supp
> L18: - CCMath implements its math functions at compile time and at runtime without calling the system math functions.
> L22: - Aims for correctly rounded results in all four standard floating-point rounding modes.

## 星数曲线

```mermaid
xychart-beta
    title "Rinzii/ccmath 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 101 --> 105
    line [102, 104, 104]
```

2026-12-21 102 → 2027-01-02 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `519a5eb86e70` · [字段定义](../../DATASET.md)*
