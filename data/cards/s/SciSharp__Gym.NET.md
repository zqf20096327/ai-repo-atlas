# SciSharp/Gym.NET

⭐ 141 · C# · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/SciSharp/Gym.NET) · [官网](https://scisharp.github.io/Gym.NET/) · 组织维护

**.NET 开发者的强化学习环境库：Gymnasium 环境的纯 C# 移植**

Gymnasium 1.4.0 环境与 API 在 .NET 上的移植，全部以托管 C# 实现，内含 Box2D 2.3.0 与 C# 编写的 MuJoCo 引擎，无需安装原生代码或 CPython。提供 44 个环境 id、全部十个空间类型、除 Atari/JAX 转换外的全部 wrapper、同步与异步向量环境，并以运行 Gymnasium 的对等测试套件逐调用核对同一 seed 与动作下的观测、奖励与帧是否逐位一致。目标 .NET 8/10/11，经 NuGet 分发，另附各环境示例工程与性能基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个 Gymnasium 环境 id，含 Box2D 与 MuJoCo 引擎的纯托管 C# 实现
- 同一 seed 与动作下与 Gymnasium 逐位/逐像素一致，由进程内对等测试套件核对
- AsyncVectorEnv 以工作线程步进子环境，无进程与 GIL
- 注册表支持 Gymnasium.Make/MakeVec/Register 与自定义环境校验器

## 适用场景

- 在 C# 项目中训练与评估强化学习智能体
- 把现有 Gymnasium 实验迁移到 .NET 并核对结果一致
- 基于已有 Env 契约编写并注册新环境

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L11:  Gym.NET is a native .NET library for reinforcement learning: Gymnasium's environments and API, the same results fo
> L19: Gym.NET gives .NET code the environments that Python's Gymnasium gives reinforcement-learning research, without emb
> L21: environment ids and the same numbers, with vector environments that step on worker threads instead of processes. It

## 星数曲线

```mermaid
xychart-beta
    title "SciSharp/Gym.NET 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-05"]
    y-axis "stars" 139 --> 142
    line [140, 141, 140, 141, 141]
```

2026-11-02 140 → 2026-12-05 141（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ae83ad8c4edb` · [字段定义](../../DATASET.md)*
