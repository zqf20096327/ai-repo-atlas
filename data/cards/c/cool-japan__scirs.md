# cool-japan/scirs

⭐ 323 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/cool-japan/scirs) · [官网](https://github.com/cool-japan/scirs) · 组织维护 · 中文 README

**为 Rust 开发者提供 SciPy 兼容的科学计算与 ML 基础设施**

纯 Rust 实现的科学计算与 AI/ML 基础设施，提供与 SciPy 兼容的 API，默认零 C/C++/Fortran 系统依赖（BLAS/LAPACK 用 OxiBLAS、FFT 用 OxiFFT），覆盖线性代数、统计、机器学习、信号处理、计算机视觉等模块，含 29 个 workspace crate 与 Python 绑定。通过 SIMD 优化性能，支持 Linux/macOS/Windows/WebAssembly。README 的发布说明中列出多项已知问题与跨版本行为变更（FFT、softmax、矩阵乘积等），并提醒使用者复核受影响的计算结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现，默认零 C/C++/Fortran 依赖，跨 Linux/macOS/Windows/WebAssembly
- SciPy 兼容 API，29 个 workspace crate、81,100+ 公开 API 项
- SIMD 优化的线性代数/FFT/信号处理内核
- 提供 scirs2-neural、scirs2-autograd 等机器学习与自动微分模块及 Python 绑定

## 适用场景

- 在 Rust 项目中做线性代数、统计与信号处理计算
- 用 Rust 训练/运行神经网络模型
- 需要无系统依赖、可编译到 WebAssembly 的科学计算库

## 场景标签

 · 领域:科学计算/机器学习基础设施

## 证据(README 行号)

> L10: SciRS2 is a comprehensive scientific computing and AI/ML infrastructure in **Pure Rust**, providing SciPy-compatibl
> L28: 📊 **Comprehensive**: Linear algebra, statistics, ML, FFT, signal processing, computer vision, and more
> L32: SciRS2 provides a complete ecosystem for scientific computing, data analysis, and machine learning in Rust, with pr

## 星数曲线

```mermaid
xychart-beta
    title "cool-japan/scirs 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 311 --> 324
    line [313, 312, 313, 315, 316, 317, 318, 319, 320, 322, 323, 323]
```

2026-12-04 313 → 2027-01-02 323（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `282213d9145d` · [字段定义](../../DATASET.md)*
