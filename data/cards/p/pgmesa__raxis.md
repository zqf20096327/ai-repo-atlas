# pgmesa/raxis

⭐ 71 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/pgmesa/raxis) · 个人维护

**面向学习者的 PyTorch 核心可读 C++20 重实现**

用 C++20 从零重写 PyTorch 核心（ATen 张量库与 autograd 引擎），提供 pybind11 Python 绑定，保留 TensorIterator、运行时 CPU 分发、BLAS/MKL 等机制。支持张量视图与广播、类型提升、逐元素运算、归约、matmul、autograd，以及足以训练 MLP/CNN/ViT/GPT-2 的 nn/optim 包，后端覆盖 CPU 与 NVIDIA GPU（不用 cuDNN）。源起于作者理解 PyTorch 内部实现的学习项目，配套博客文章系列。状态为 alpha；提供 CPU/CUDA pip 包，也可从源码构建；检查点格式与 PyTorch 兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- C++20 重实现 ATen 张量库与 autograd 引擎，附 pybind11 Python 绑定
- CPU 内核按 ISA（AVX2/AVX512/NEON）编译、运行时分发；CUDA 后端以独立插件包形式安装
- 提供自研 FlashAttention-2 风格注意力内核；raxis.save/load 使用 PyTorch 检查点格式
- 可作为无 Python 的 C++20 CMake 库使用

## 适用场景

- 想逐行读懂 PyTorch 内部（张量、autograd、内核分发）的开发者
- 在 CPU/ARM 等环境用较小的 wheel 训练小型深度学习模型
- 训练结果在 Raxis 与 PyTorch 间互载的实验
- 在 C++ 项目中直接使用张量与自动微分

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L9: Raxis is a from-scratch re-implementation of the core of PyTorch, the ATen
> L29: > promotion, elementwise ops, reductions, matmul, autograd, and an `nn`/`optim`
> L37: pip install raxis

## 星数曲线

```mermaid
xychart-beta
    title "pgmesa/raxis 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 64
    line [20, 31, 34, 37, 40, 44, 45, 60, 60]
```

2026-12-04 20 → 2027-01-02 60（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `17c4ecc3da29` · [字段定义](../../DATASET.md)*
