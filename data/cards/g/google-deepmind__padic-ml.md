# google-deepmind/padic-ml

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/google-deepmind/padic-ml) · [官网](https://google-deepmind.github.io/padic-ml/) · 组织维护

**面向科研人员的 p-adic 模型连续优化 JAX 库**

在 Berkovich 空间上对 p-adic 模型做连续优化的 JAX 库，实现 NeurIPS 2026 论文《Continuous Optimization for p-adic Models》中的方法。核心抽象 PArray 表示闭 p-adic 磁盘数组（Berkovich 树上的点），提供 Optax 风格的 sgd（带可选 momentum）与 adam 优化器，支持紧凑有界顶点记忆与 LRU 驱逐策略，并给出复现论文 unbounded paired Adam 设置的参数。要求 Python 3.12+，附回归、分类、模运算等示例。README 声明非 Google 官方支持产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PArray 表示闭 p-adic 磁盘数组（unit/valuation/log_radius）
- Optax 风格的 sgd 与 adam 优化器，含 LRU 有界顶点记忆
- 提供复现论文设置的参数路径与示例脚本
- pip 安装，需 Python 3.12+

## 适用场景

- 复现论文中 p-adic 模型的连续优化实验
- 在 JAX 上做 p-adic 线性回归与分类
- 研究 p-adic 表示下的语义记忆分类

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A JAX library for continuous optimization of *p*-adic models on Berkovich space,
> L28: `pml.optimizers` provides Optax-style `sgd` (with optional `momentum`) and

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/padic-ml 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ab43019159a8` · [字段定义](../../DATASET.md)*
