# Gheubj/Adaptive

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Gheubj/Adaptive) · 个人维护

**消费级硬件上的本地 AI 推理基准、运行时管理与优化工具包**

面向消费级硬件的本地 AI 推理工具包：通过本地 llama.cpp 运行时执行用户提供的 GGUF 模型，提供硬件探测与指纹、可复现基准测试、运行时安装与回滚管理、Hugging Face GGUF 元数据检索与显式下载，以及实验性 AutoTune 配置搜索（启发式/随机/Optuna TPE/连续减半/Pareto）。附带本地 OpenAI 兼容 API 服务（仅绑定 127.0.0.1）。当前为 Alpha 阶段，验证范围限于 Linux x86_64 CPU；AutoTune 为 research-only，未证实加速效果。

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

- 硬件探测、能力证据、稳定指纹与 CPU/内存微基准
- 通过 llama.cpp 运行本地 GGUF 模型，支持流式、取消与超时处理
- 可复现基准测试与确定性质量评估、配置对比
- 实验性 AutoTune 配置搜索（Optuna TPE、successive-halving、Pareto）

## 适用场景

- 在本地消费级硬件上运行 GGUF 模型并管理 llama.cpp 运行时
- 对不同推理配置做可复现的基准测试与对比
- 检索 Hugging Face 元数据并显式下载兼容的 GGUF 模型

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L8: Adaptive is an open-source toolkit designed to simplify, benchmark, manage, and optimize local AI
> L21: Today, Adaptive provides hardware inspection, local GGUF execution, reproducible benchmarking,
> L25: Phase 7 adds an evidence-only runtime registry and selection interface. `llama.cpp` and

## 星数曲线

```mermaid
xychart-beta
    title "Gheubj/Adaptive 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 21
    line [20, 19, 18, 18]
```

2026-12-03 20 → 2026-12-31 18（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5592fb297b3c` · [字段定义](../../DATASET.md)*
