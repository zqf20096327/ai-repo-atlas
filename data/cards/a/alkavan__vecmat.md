# alkavan/vecmat

⭐ 47 · C · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/alkavan/vecmat) · 个人维护

**面向 2D/3D 图形、物理与机器学习场景的 C 语言数学与线性代数库**

以 C11 编写的单头文件数学库：提供向量/矩阵/四元数等值类型 API、OpenGL/Vulkan/D3D 裁剪空间预设、稠密代数与 GEMM、稀疏求解器（GMRES/AMG/CSC）、softmax/SiLU/RMSNorm、FFT 与积分器，并包含连续介质应变、状态方程、SPH、辐射输运等物理计算模块。核心机制是运行时 SIMD 分发（scalar→AVX→AVX-512/NEON→SVE 分层）与可注册的自定义后端/设备 API。自述当前尚非 GLM+OpenBLAS+PETSc 栈的完整替代，也不是物理/图形引擎。通过 CMake FetchContent 或 find_package 引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时 SIMD 分发，按 CPU 特性自动选择 scalar/AVX/AVX2/AVX-512/NEON/SVE 内核
- 单头文件引入，默认按值传参的 vector2/3/4、matrix2/3/4、quaternion API
- 数值扩展层含 GEMM、LU/QR/SVD/Cholesky、GMRES/AMG 稀疏求解、FFT 与随机采样
- 高级物理模块：连续介质应变、Mie-Grüneisen 等状态方程、SPH、辐射离散纵标扫描

## 适用场景

- 在 C/C++ 图形程序中做 2D/3D 变换与裁剪空间矩阵计算
- 为物理模拟（流体、SPH、结构力学）提供数值内核
- 机器学习推理路径中的 GEMM、softmax、RMSNorm 等算子计算

## 场景标签

 · 领域:开发者工具/数学计算库

## 证据(README 行号)

> L2: A simple math and linear algebra library in C for 2D/3D graphics,
> L60: - Stay **portable C11**, easy to pull in with CMake (`FetchContent` or `find_package`).
> L64: - At the current state — not a complete replacement for GLM+OpenBLAS+PETSc stack.

## 星数曲线

```mermaid
xychart-beta
    title "alkavan/vecmat 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 45 --> 48
    line [46, 47]
```

2026-12-27 46 → 2026-12-28 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a6a1c94be36a` · [字段定义](../../DATASET.md)*
