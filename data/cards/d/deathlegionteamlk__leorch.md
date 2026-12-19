# deathlegionteamlk/leorch

⭐ 38 · Rust · MIT · 推送 2026-07-14 · [GitHub](https://github.com/deathlegionteamlk/leorch) · 组织维护

**用 Rust 从零实现的深度学习框架，供学习底层原理**

Leorch 是用 Rust 从零编写的深度学习框架，不依赖 PyTorch 或 libtorch 绑定，自身实现张量运算（基于 ndarray）、自动微分计算图、NN 层（Linear/Conv2D/BN 等）、损失函数、优化器（SGD/Adam 等）、学习率调度器与 DataLoader。API 设计贴近 PyTorch 以便概念对照，定位为理解深度学习框架内部机制的代码库。CPU 运算通过 rayon 并行，GPU/CUDA 支持在路线图中尚未实现。通过 Cargo.toml 依赖或 git clone 后 cargo build 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现张量、autograd、层、优化器全栈，无 PyTorch 绑定
- API 设计贴近 PyTorch，概念可对照
- CPU 运算经 rayon 并行
- 提供 XOR、线性回归、分类器、Conv2D 等 5 个示例

## 适用场景

- 想了解 PyTorch 底层机制的开发者阅读与对照源码
- 在 Rust 项目中实验小型神经网络训练
- 学习 autograd 计算图与优化器实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: Leorch is a deep learning framework written in Rust. Not a wrapper around PyTorch. Not bindings to libtorch. An actu
> L9: If you've ever used PyTorch and wondered what's happening under the hood, this codebase is a good place to look. The

## 星数曲线

```mermaid
xychart-beta
    title "deathlegionteamlk/leorch 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 22 --> 39
    line [23, 24, 26, 27, 26, 27, 28, 29, 30, 31, 32, 33, 34, 36, 37, 38, 38]
```

2026-11-20 23 → 2026-12-19 38（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-29 · 置信度 high · 依据 README sha `78cdb94a46ed` · [字段定义](../../DATASET.md)*
