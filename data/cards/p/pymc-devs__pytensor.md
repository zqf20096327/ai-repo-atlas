# pymc-devs/pytensor

⭐ 660 · Python · BSD-3-Clause · 推送 2026-12-26 · [GitHub](https://github.com/pymc-devs/pytensor) · [官网](https://pytensor.readthedocs.io) · 组织维护

**多维数组数学表达式的定义、优化与编译求值库**

纯 Python 的可扩展计算图框架：以符号方式声明数学表达式，自动求导（pytensor.grad），在编译时对图做优化（删除冗余运算、替换为 BLAS 等高效实现），并提供 C、JAX、Numba 三种编译后端的图转译框架。与 PyTorch/TensorFlow 不同，其静态图可就地修改以支持高级优化。作为 PyMC 的计算后端，服务概率编程与统计计算场景，通过 pip/conda 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可扩展符号计算图框架，支持自定义算子与图优化
- 图转译框架：C / JAX / Numba 三种编译路径
- 静态图可就地修改，支持高级优化
- 自动求导与 BLAS 替换等编译期优化

## 适用场景

- 为贝叶斯推断模型提供高效计算后端
- 定义并编译涉及多维数组的数学表达式
- 对科学计算图做自动求导与性能优化

## 场景标签

 · 领域:科学计算/统计计算基础设施

## 证据(README 行号)

> L8: |Project Name| is a Python library that allows one to define, optimize, and
> L10: It provides the computational backend for `PyMC <https://github.com/pymc-devs/pymc>`__.
> L15: - Extensible graph framework suitable for rapid development of custom operators and symbolic optimizations

## 星数曲线

```mermaid
xychart-beta
    title "pymc-devs/pytensor 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 654 --> 662
    line [655, 656, 657, 658, 659, 660, 661, 660, 660]
```

2026-11-28 655 → 2026-12-27 660（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `79af66bcf650` · [字段定义](../../DATASET.md)*
