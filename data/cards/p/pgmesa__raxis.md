# pgmesa/raxis

⭐ 37 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/pgmesa/raxis) · 个人维护

**PyTorch 核心的 C++20 可读重实现：张量+autograd 可训练模型**

从零重实现 PyTorch 的 ATen 张量库与 autograd 引擎，用 C++20 编写并提供 pybind11 Python 绑定，保留 TensorIterator、运行时 CPU dispatch、BLAS/MKL 等机制，不使用 cuDNN。支持 views、广播、类型提升、reductions、matmul 与 nn/optim 包，可训练 MLP、CNN、ViT 与 GPT-2，支持 CPU 与 NVIDIA GPU（CUDA 12/13 独立后端包）。状态为 alpha，主要面向想阅读理解 PyTorch 内部实现的读者，亦可从 C++ 直接链接使用。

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

- C++20 重实现 ATen 张量库与 autograd，附 pybind11 绑定与 CMake 包
- CPU/CUDA 双后端，CUDA 作为独立 wheel（raxis-cuda12/13）按需安装
- 支持训练 MLP、CNN（Conv1d/2d、BatchNorm）、ViT 与 GPT-2
- checkpoint 使用 PyTorch 格式，raxis.save/load 与 PyTorch 互通

## 适用场景

- 阅读源码学习 PyTorch 内部张量与 autograd 机制
- 在 CPU 或 NVIDIA GPU 上训练小型深度学习模型
- 在 C++ 项目中以 CMake 包形式使用张量与 autograd
- 在无 cuDNN 环境的 GPU 上运行卷积训练

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L9: Raxis is a from-scratch re-implementation of the core of PyTorch, the ATen
> L27: > promotion, elementwise ops, reductions, matmul, autograd, and an `nn`/`optim`
> L35: pip install raxis

## 星数曲线

```mermaid
xychart-beta
    title "pgmesa/raxis 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 19 --> 38
    line [20, 31, 34, 37]
```

2026-12-04 20 → 2026-12-07 37（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8e95d86bafff` · [字段定义](../../DATASET.md)*
