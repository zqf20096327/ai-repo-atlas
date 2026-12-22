# jax-ml/jax-tpu-embedding

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jax-ml/jax-tpu-embedding) · [官网](https://jax-tpu-embedding.readthedocs.io/) · 组织维护

**为 JAX 提供 TPU SparseCore 大规模 embedding 加速的库**

JAX SparseCore（jax-tpu-embedding）使 JAX 用户能调用 TPU v5p 及之后世代中的 SparseCore 加速器，用于 embedding lookup 等稀疏、不规则内存访问工作负载（如深度学习推荐模型），也可加速 HBM 中的其他动态稀疏计算。通过 PyPI 安装；TPU 加速需在可访问 TPU v5p+ 硬件的环境中配合相应 jax/jaxlib TPU 版本运行。README 说明这是研究项目而非 Google 官方产品，自由线程 Python 3.14 支持为实验性，需约束 orbax-checkpoint 版本以避免源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 利用 TPU v5p+ 中的 SparseCore 加速器
- 面向 embedding lookup 与稀疏动态工作负载
- 提供 Flax 与 Primitives 教程及 SPAX (SparseCore API V2)
- 支持实验性 free-threaded Python 3.14 wheels

## 适用场景

- 在 TPU 上训练大规模推荐模型的 embedding 层
- 加速存储于 HBM 的大规模稀疏/动态计算工作负载
- 基于 Flax 的 embedding 模型开发与教程学习

## 场景标签

 · 领域:深度学习基础设施/硬件加速

## 证据(README 行号)

> L13: JAX SparseCore provides support for leveraging the SparseCore accelerators
> L18: computation. While they excel at tasks like embedding lookups (common in deep
> L23: This is a research project, not an official Google product. Expect sharp edges.

## 星数曲线

```mermaid
xychart-beta
    title "jax-ml/jax-tpu-embedding 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-05", "2026-12-22"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-23 40 → 2026-12-22 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3e15c8f1ea13` · [字段定义](../../DATASET.md)*
