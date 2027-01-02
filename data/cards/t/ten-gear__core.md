# ten-gear/core

⭐ 60 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ten-gear/core) · [官网](https://tengear.ca) · 个人维护

**从零实现的 TypeScript 机器学习框架，含 CUDA/WebGPU 后端**

面向 TypeScript 的从零构建机器学习框架，明确标注用于学习 ML 框架与模型的内部机制。包含张量、反向模式自动微分、层（Linear/MLP/Conv2d/FlashAttention/RoPE 等）、SGD 与 AdamW 优化器，提供 TypeScript CPU、原生 CPU、CUDA 12 与 WebGPU 四种后端。通过 tensorScope 手动管理张量生命周期，运行示例含 MNIST 训练，仓库可用 CMake 构建。MIT 许可。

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

- 张量、autograd、反向传播、优化器一体化实现
- 四种后端：TypeScript CPU、原生 CPU、CUDA 12、WebGPU
- 提供 FlashAttention、RoPE 等注意力相关层
- tensorScope 机制自动释放训练循环中的中间张量

## 适用场景

- 在 TypeScript 环境中构建和训练小型神经网络
- 学习 ML 框架的自动微分与后端实现原理
- 在 CUDA 或 WebGPU 上运行训练基准测试

## 场景标签

 · 领域:机器学习/开发框架

## 证据(README 行号)

> L5: TenGear is a small from-scratch machine learning framework for TypeScript.
> L72: - Tensors from numbers, lists, and nested lists, with broadcasting, reductions, `matmul`, `conv1d`, and `conv2d`
> L78: - Backends: TypeScript CPU, native CPU, CUDA 12, and WebGPU

## 星数曲线

```mermaid
xychart-beta
    title "ten-gear/core 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 52 --> 61
    line [53, 60, 60]
```

2026-12-31 53 → 2027-01-02 60（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `11abb827f980` · [字段定义](../../DATASET.md)*
