# cool-japan/scirs

⭐ 320 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/cool-japan/scirs) · [官网](https://github.com/cool-japan/scirs) · 组织维护

**给 Rust 用户提供 SciPy 兼容的科学计算与 ML 库**

以 Rust 编写的科学计算与 AI/ML 基础设施，提供与 SciPy 兼容的 API，覆盖线性代数、统计、FFT、信号处理、机器学习、计算机视觉等领域，共 29 个 workspace crate。默认纯 Rust 实现（OxiBLAS/OxiFFT），无需 C/C++/Fortran 系统依赖，支持 Linux/macOS/Windows/WebAssembly，通过 cargo 从 crates.io 安装。发布说明中披露了此前版本多项数值错误与静默回退梯度等问题及其修复情况。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- SciPy 兼容 API，覆盖 29 个 crate 的科学计算与 ML 模块
- 默认纯 Rust 实现，零 C/C++/Fortran 系统依赖
- 支持 Linux/macOS/Windows/WebAssembly 平台
- scirs2-autograd 自动微分与 scirs2-neural 神经网络模块

## 适用场景

- 在 Rust 项目中进行线性代数与统计分析
- 用纯 Rust 工具链做信号处理与 FFT
- 在 Rust 中训练与运行神经网络模型

## 场景标签

 · 领域:科学计算/机器学习库

## 证据(README 行号)

> L10: SciRS2 is a comprehensive scientific computing and AI/ML infrastructure in **Pure Rust**, providing SciPy-compatibl
> L28: 📊 **Comprehensive**: Linear algebra, statistics, ML, FFT, signal processing, computer vision, and more
> L32: SciRS2 provides a complete ecosystem for scientific computing, data analysis, and machine learning in Rust, with pr

## 星数曲线

```mermaid
xychart-beta
    title "cool-japan/scirs 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 311 --> 321
    line [312, 313, 312, 313, 315, 316, 317, 318, 319, 320, 320]
```

2026-11-29 312 → 2026-12-28 320（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d465fb6d8d80` · [字段定义](../../DATASET.md)*
