# Rinzii/ccmath

⭐ 104 · C++ · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Rinzii/ccmath) · [官网](https://ccmath.readthedocs.io/) · 个人维护

**给 C++ 开发者的 constexpr 编译期数学库，可替代 <cmath>**

CCMath 是 header-only 的 C++ <cmath> 替代实现，基于 C++17，在编译期与运行时均自行实现数学函数而不调用系统 libm。提供可选的确定性模式（跨平台 float/double 位级一致结果）、x86 上的 AVX2/SSE2 与运行时 CPU 检测，并针对 MPFR 与标准库实现做精度验证，目标是在四种浮点舍入模式下正确舍入。通过复制头文件或 CMake/MSBuild/Meson/Premake/Bazel 集成，无需配置步骤；README 另给出各平台/编译器支持矩阵与基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- header-only constexpr 实现，复制 include/ccmath 即可使用，无需配置
- 编译期与运行时均不调用系统数学函数
- 可选确定性模式实现跨平台位级一致结果
- AVX2/SSE2 支持与可选的运行时 CPU 检测

## 适用场景

- 在 C++ 项目中做 constexpr 编译期数学计算
- 需要跨平台可复现浮点结果的数值程序
- 嵌入式或跨架构（ARM64/wasm32/RISC-V 等）部署的 C++ 工程

## 场景标签

 · 领域:软件开发/数值计算基础库

## 证据(README 行号)

> L11: CCMath is a header-only, `constexpr` drop-in replacement for the C++ standard mathematics library (`<cmath>`), supp
> L16: - API modeled on the C++ standard library’s `<cmath>` to be a drop in replacement.

## 星数曲线

```mermaid
xychart-beta
    title "Rinzii/ccmath 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-31"]
    y-axis "stars" 101 --> 105
    line [102, 104, 104]
```

2026-12-21 102 → 2026-12-31 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ebabf3112573` · [字段定义](../../DATASET.md)*
