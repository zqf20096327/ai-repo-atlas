# alkavan/vecmat

⭐ 48 · C · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/alkavan/vecmat) · 个人维护

**面向 2D/3D 图形、物理与机器学习的 C 语言数学与线性代数库**

纯 C11 实现的单头文件数学库，覆盖向量/矩阵/四元数、裁剪空间变换、GEMM、稀疏与稠密求解器（GMRES、AMG、LU/QR/SVD）、FFT、softmax/SiLU/RMSNorm 等，并附带连续介质力学、SPH、辐射输运等高级物理模块。核心机制是运行时 SIMD 分发：按注册后端→SVE2→SVE→NEON→AVX-512F→AVX2→AVX→scalar 的顺序选择内核，并提供 CPU/GPU/NPU 设备抽象层。x86 下限为 AVX，不支持 SSE。通过 CMake FetchContent 或 find_package 引入，BSD 3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时 SIMD 分发，应用无需传递 ISA 编译标志
- 单头文件引入，统一导出 fp32/fp64 双精度（name32/name64 符号）
- 覆盖 OpenGL/Vulkan/D3D 三种裁剪空间预设
- 含 GMRES、AMG、SPH、Mie-Grüneisen 状态方程等数值与物理模块

## 适用场景

- 2D/3D 图形程序中的向量矩阵运算与裁剪空间变换
- 物理仿真（SPH 流体、连续介质应力、辐射输运）的数值内核
- 机器学习侧的 GEMM、softmax、RMSNorm 等算子计算

## 场景标签

 · 领域:数学/数值计算

## 证据(README 行号)

> L2: A simple math and linear algebra library in C for 2D/3D graphics,
> L10: * Dense algebra and GEMM
> L11: * Softmax, SiLU, and RMSNorm

## 星数曲线

```mermaid
xychart-beta
    title "alkavan/vecmat 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-27 46 → 2027-01-02 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `b20f58c16f71` · [字段定义](../../DATASET.md)*
