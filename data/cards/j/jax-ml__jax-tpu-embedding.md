# jax-ml/jax-tpu-embedding

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/jax-ml/jax-tpu-embedding) · [官网](https://jax-tpu-embedding.readthedocs.io/) · 组织维护

**为 JAX 用户在 TPU SparseCore 上加速大规模 embedding 计算**

JAX 生态的库，用于利用 TPU v5p 及之后代际中内置的 SparseCore 加速器。SparseCore 是面向稀疏、不规则内存访问与计算负载的专用处理器，典型用途是深度学习推荐模型中的 embedding lookup，也可加速存于 HBM 的其他动态稀疏负载。通过 pip 从 PyPI 安装，TPU 加速需能访问 TPU v5p+ 环境并安装对应 jax/jaxlib TPU 版本。README 声明这是研究项目而非官方 Google 产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 利用 TPU v5p+ 中的 SparseCore 加速器
- 面向 embedding lookup 等稀疏不规则负载加速
- 提供 Flax 与 Primitives 教程及 SPAX (SparseCore API V2)
- pip 从 PyPI 安装

## 适用场景

- 在 TPU 上训练深度学习推荐模型中的 embedding
- 加速 HBM 上大规模数据集的动态稀疏计算

## 场景标签

 · 领域:深度学习/硬件加速

## 证据(README 行号)

> L13: JAX SparseCore provides support for leveraging the SparseCore accelerators
> L32: pip install jax-tpu-embedding

## 星数曲线

```mermaid
xychart-beta
    title "jax-ml/jax-tpu-embedding 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-18", "2026-11-27", "2026-12-05", "2026-12-06"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-06 38 → 2026-12-06 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `260368f35095` · [字段定义](../../DATASET.md)*
