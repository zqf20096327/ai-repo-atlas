# Rinzii/ccmath

⭐ 104 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Rinzii/ccmath) · [官网](https://ccmath.readthedocs.io/) · 个人维护

**给 C++ 开发者的 constexpr 编译期数学库**

CCMath 是一个 header-only 的 constexpr C++ 数学库，定位为标准库 <cmath> 的即插即用替代品，要求 C++17 及以上。核心特性包括编译期求值、可选的跨平台位级一致的确定性模式、四种舍入模式下的正确舍入目标，以及通过与 MPFR 和标准库实现的精度对比测试验证。安装方式覆盖复制头文件、CMake、MSBuild、Meson、Premake 与 Bazel，支持 x86-64、ARM64、wasm 及多种 QEMU 模拟架构。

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

- header-only、constexpr 的 <cmath> 即插即用替代实现
- 可选确定性模式：float/double 跨平台位级一致
- 提供 CMake/MSBuild/Meson/Premake/Bazel 五种构建系统集成方式
- 支持 x86-64/ARM64/wasm 及 RISC-V、s390x、PowerPC64 等 QEMU 架构

## 适用场景

- 在 C++ 项目中用编译期常量数学替换 <cmath> 调用
- 需要跨平台位级一致浮点结果的数值程序
- 嵌入式或 WASM 目标上的 C++ 数值计算

## 场景标签

 · 领域:软件开发/数值计算库

## 证据(README 行号)

> L11: CCMath is a header-only, `constexpr` drop-in replacement for the C++ standard mathematics library (`<cmath>`), supp
> L16: - API modeled on the C++ standard library’s `<cmath>` to be a drop in replacement.

## 星数曲线

```mermaid
xychart-beta
    title "Rinzii/ccmath 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 101 --> 105
    line [102, 104, 104]
```

2026-12-21 102 → 2026-12-24 104（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a9ee4926d955` · [字段定义](../../DATASET.md)*
