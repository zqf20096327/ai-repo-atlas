# AlbMLpy/tnkm

⭐ 10 · Python · MIT · 推送 2026-08-10 · [GitHub](https://github.com/AlbMLpy/tnkm) · [官网](https://albmlpy.github.io/tnkm/) · 个人维护

**基于 JAX 的张量网络核机器研究库，面向时序与系统辨识**

TNKM 是一个基于 JAX 的机器学习库，将核方法与低秩张量分解结合，构建带显式秩控制的模型，提供 CP 与 TT 两种张量网络核机器、多项式/傅里叶/B 样条等特征映射，支持 ALS 与基于 Optax 的梯度优化，利用 JAX 的 JIT 编译与硬件加速。定位为研究软件，面向机器学习、系统辨识与时序建模研究方向，提供 PyPI 与源码安装、文档与 Zenodo/arXiv 引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CP 与 TT 张量网络核机器实现
- 多项式、傅里叶、B 样条等特征映射
- ALS 与梯度优化（Optax），显式秩控制
- JAX 原生实现，支持 JIT 编译与硬件加速

## 适用场景

- 做核方法与低秩张量分解结合的机器学习研究
- 非线性系统辨识建模
- 时间序列建模实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: TNKM is a JAX-based library for machine learning with tensor-network parameterizations.
> L14: It combines kernel methods with low-rank tensor decompositions to build scalable models with explicit rank control.
> L16: TNKM is intended for research in machine learning, system identification, and time-series modeling.

## 星数曲线

```mermaid
xychart-beta
    title "AlbMLpy/tnkm 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `af3cc6b4bfe1` · [字段定义](../../DATASET.md)*
