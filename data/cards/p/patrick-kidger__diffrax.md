# patrick-kidger/diffrax

⭐ 2,146 · Python · Apache-2.0 · 推送 2026-09-06 · [GitHub](https://github.com/patrick-kidger/diffrax) · 个人维护

**JAX 上的可微分数值微分方程求解器库**

基于 JAX 的数值微分方程求解库，支持 ODE/SDE/CDE 求解，内置 Tsit5、Dopri8、辛几何、隐式等多种求解器，统一处理各类方程。所有组件支持 vmap，状态可用 PyTree，支持稠密解、多种反向传播伴随方法及神经微分方程。面向使用 JAX 的科研与深度学习开发者，通过 pip 安装，需 Python 3.10+。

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

- ODE/SDE/CDE 统一求解框架
- 多种求解器（Tsit5、Dopri8、辛几何、隐式）
- vmappable 一切组件，状态支持 PyTree
- 支持神经微分方程与多种伴随反传方法

## 适用场景

- 科研中求解可微分的常微分/随机微分方程
- 构建与训练神经微分方程模型
- 在 JAX 生态中做动力系统的 GPU 加速模拟

## 场景标签

 · 领域:科学计算/机器学习

## 证据(README 行号)

> L2:  Numerical differential equation solvers in JAX. Autodifferentiable and GPU-capable.
> L4: Diffrax is a JAX-based library providing numerical differential equation solvers.

## 星数曲线

```mermaid
xychart-beta
    title "patrick-kidger/diffrax 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2130 --> 2147
    line [2131, 2132, 2134, 2135, 2136, 2137, 2138, 2139, 2140, 2141, 2142, 2143, 2145, 2146, 2146]
```

2026-11-24 2,131 → 2026-12-23 2,146（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `f4c5f8df55dd` · [字段定义](../../DATASET.md)*
