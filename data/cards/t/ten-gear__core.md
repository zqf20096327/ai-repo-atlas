# ten-gear/core

⭐ 60 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ten-gear/core) · [官网](https://tengear.ca) · 个人维护

**TypeScript 从零实现的机器学习框架，含 CUDA/WebGPU 后端**

TenGear 是一个以 TypeScript 为主、C++/CUDA 为底层加速、从零编写的机器学习框架。提供张量（广播、reductions、matmul、卷积）、反向模式自动求导、Linear/MLP/Conv2d/Embedding/FlashAttention/RoPE 等层、SGD/AdamW 优化器，以及自定义 CUDA kernel 与 WebGPU shader。支持四种后端：TypeScript CPU、原生 CPU、CUDA 12、WebGPU；通过 tensorScope 手动管理张量内存释放。README 明确面向学习机器学习框架与模型原理的场景，示例覆盖标量自动求导、张量训练、MNIST 卷积网络与后端基准计时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 张量、自动求导、反向传播、层与优化器一体的 from-scratch 框架
- 四种后端：TypeScript CPU、原生 CPU、CUDA 12、WebGPU
- 自定义 CUDA kernel 与 WebGPU shader
- tensorScope 机制自动释放中间张量，避免训练循环内存堆积

## 适用场景

- 在 TypeScript 中从零实现和理解机器学习框架的内部机制
- 用 CUDA 或 WebGPU 后端训练小型神经网络（如 MNIST 卷积网络）
- 对比不同后端下同步 matmul 的执行耗时

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: TenGear is a small from-scratch machine learning framework for TypeScript.
> L7: It includes tensors, autograd, backpropagation, layers, optimizers, custom CUDA Kernels, and custom WebGPU Shaders.
> L78: - Backends: TypeScript CPU, native CPU, CUDA 12, and WebGPU

## 星数曲线

```mermaid
xychart-beta
    title "ten-gear/core 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 52 --> 61
    line [53, 60]
```

2026-12-31 53 → 2027-01-01 60（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ec2fe343e812` · [字段定义](../../DATASET.md)*
