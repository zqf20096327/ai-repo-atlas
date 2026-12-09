# Gheubj/Adaptive

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Gheubj/Adaptive) · 个人维护

**面向消费级硬件的本地 AI 推理基准与运行时管理工具箱**

本地优先的工具箱，围绕用户自备的 llama.cpp 运行时与 GGUF 模型工作：提供硬件探测与指纹、本地 GGUF 推理（流式、取消、超时、RAM 准入）、可复现基准工作负载、运行时安装管理与回滚，以及实验性 AutoTune 配置搜索（启发式/随机/Optuna TPE/successive-halving/Pareto）。AutoTune 为研究用途，预注册实验 0/4 假设通过，验证过的平台仅 Linux x86_64 CPU。需源码安装，不发 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 硬件探测、稳定指纹与受限 CPU/内存微基准
- 通过 llama.cpp 执行本地 GGUF 推理（流式/取消/超时）
- 运行时安装计划、完整性校验、回滚与离线复用
- 实验性 AutoTune：Optuna TPE、successive-halving、Pareto 多策略

## 适用场景

- 在消费级 CPU 机器上跑 GGUF 模型并测量真实性能
- 对比不同线程/上下文配置的推理基准结果
- 管理本地 llama.cpp 运行时的安装与回滚

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Adaptive is an open-source toolkit designed to simplify, benchmark, manage, and optimize local AI
> L18: Today, Adaptive provides hardware inspection, local GGUF execution, reproducible benchmarking,
> L27: - Local GGUF inference through llama.cpp, including streaming, cancellation, timeout handling, and

## 星数曲线

```mermaid
xychart-beta
    title "Gheubj/Adaptive 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-12-03 20 → 2026-12-09 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `824d0bf0bacf` · [字段定义](../../DATASET.md)*
