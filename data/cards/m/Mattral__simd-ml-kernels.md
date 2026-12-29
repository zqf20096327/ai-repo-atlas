# Mattral/simd-ml-kernels

⭐ 14 · C++ · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/Mattral/simd-ml-kernels) · 个人维护

**为 Python/NumPy 用户提供神经网络推理核心运算的手写 x86 SIMD 内核库**

C++17 编写的 x86 SIMD 内核库，覆盖 GEMM、decode 阶段的 GEMV（逐 token 生成文本时的主要运算）以及激活与归一化函数，支持 FP32/FP16/BF16 及 Q8_0/Q4_0 权重。通过 pybind11 从 Python 在 NumPy 数组上调用；按 CPUID+XGETBV 分发到 scalar/AVX2/AVX-512 内核表，VNNI 与 BF16-dot 在表内选择。每个内核对照 float64 参考给出误差界，并与 OpenBLAS、PyTorch 或 llama.cpp 同核同进程基准对比，基准数据以 JSON 文件随仓库提交。默认单线程、无 autograd、无模型运行时、无批处理逻辑，仅支持 x86-64 向量化；README 明确说明仅追求 CPU 上模型运行速度的用户应改用其他库。面向想阅读内核实现与测量依据、在 NumPy 下做 decode 形状运算、以及在同一台机器上比较不同指令集内核的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手写 scalar/AVX2/AVX-512 内核表，按 CPUID+XGETBV 自动分发，VNNI/BF16-dot 表内选择
- 每个内核对照 float64 参考测试并给出误差界，与 OpenBLAS/PyTorch/llama.cpp 同核基准
- 支持 FP32/FP16/BF16 与 Q8_0/Q4_0（ggml block 格式字节一致）权重的 decode GEMV
- 基准数字均来自仓库内提交的 JSON 结果文件，附 Where it loses 局限清单

## 适用场景

- 阅读矩阵乘与内存受限 GEMV 如何接近硬件极限及其测量依据
- 在 NumPy 数组上对 FP32/FP16/BF16 权重计算 decode 形状的 x @ W.T
- 在同一台机器上测试并比较 scalar、AVX2、AVX-512 内核表

## 场景标签

 · 领域:机器学习基础设施/数值内核

## 证据(README 行号)

> L9: simd-ml-kernels is a C++17 library of hand-written x86 SIMD kernels for the
> L12: token at a time, and activation and normalization functions. You call it from
> L26:  matrix) from NumPy, on FP32, FP16 or BF16 weights;

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/simd-ml-kernels 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [16, 14, 14]
```

2026-11-30 16 → 2026-12-29 14（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8f8bc1e113ee` · [字段定义](../../DATASET.md)*
