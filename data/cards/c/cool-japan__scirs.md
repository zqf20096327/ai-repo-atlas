# cool-japan/scirs

⭐ 317 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/cool-japan/scirs) · [官网](https://github.com/cool-japan/scirs) · 组织维护

**面向数据科学/ML 开发者的纯 Rust 科学计算库，兼容 SciPy API**

SciRS2 是以纯 Rust 实现的科学计算与 AI/ML 基础设施，提供与 SciPy 兼容的 API，覆盖线性代数、统计、机器学习、FFT、信号处理、计算机视觉等模块，由 29 个 workspace crate 组成。默认零 C/C++/Fortran 系统依赖（使用 OxiBLAS/OxiFFT），支持 Linux/macOS/Windows/WebAssembly，通过 Cargo 安装并提供 Python 绑定（scirs2-python，基于 pyo3）。README 以版本发布说明与变更日志为主，未给出模型训练部署指引。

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

- 纯 Rust 实现，零 C/C++/Fortran 系统依赖
- SciPy 兼容 API，覆盖 29 个 crate 的科学计算与 ML 模块
- 支持 Linux/macOS/Windows/WebAssembly 平台
- 提供基于 pyo3 的 Python 绑定

## 适用场景

- 在 Rust 项目中做线性代数、统计与信号处理计算
- 以 SciPy 类 API 在 Rust 中进行机器学习开发
- 编译到 WebAssembly 在浏览器中运行数值计算

## 场景标签

 · 领域:科学计算/机器学习基础设施

## 证据(README 行号)

> L10: SciRS2 is a comprehensive scientific computing and AI/ML infrastructure in **Pure Rust**, providing SciPy-compatibl
> L28: 📊 **Comprehensive**: Linear algebra, statistics, ML, FFT, signal processing, computer vision, and more

## 星数曲线

```mermaid
xychart-beta
    title "cool-japan/scirs 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 308 --> 318
    line [309, 310, 311, 312, 313, 312, 313, 315, 316, 317, 317]
```

2026-11-21 309 → 2026-12-20 317（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7f06583fd44e` · [字段定义](../../DATASET.md)*
