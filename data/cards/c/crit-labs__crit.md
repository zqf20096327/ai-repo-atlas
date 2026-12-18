# crit-labs/crit

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**供开发者的 Agent 工具集：用编码 agent 构建和优化 LLM 推理引擎**

crit 提供一套供编码 agent（如 Claude Code）使用的工具集与知识库，用于构建和优化面向特定 GPU 与目标 LLM 的推理引擎。包含：可复用的运行时基础（请求调度、内存、采样、tokenizer 等核心 SDK）、从既有引擎提炼的可复用加速策略插件、在用户机器上现场构建调优的 GPU 内核模板，以及基于硬件物理极限的评测套件 crit-eval。每个候选引擎经 smoke 检查、消融实验与 Eval 测量，全部步骤通过 CLI 记录并计入成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心运行时 SDK 覆盖请求调度、内存预算、采样、结构化输出等引擎基础能力
- 加速策略以插件形式提供，附测试与消融开关以度量各自贡献
- GPU 内核以模板发布，在用户机器上按模型形状调优，并与 FP64 参考和基准库比对
- crit-eval 测量硬件带宽与矩阵乘速率，给出各 KPI 的物理极限对照

## 适用场景

- 为自己的 GPU 和目标模型构建一个定制推理引擎
- 优化已有推理引擎并量化每项优化带来的收益
- 用统一基准公平对比多个自建推理引擎的性能

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement
> L25: Give one of these prompts to your coding agent and specify your target LLM or target engine:

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18"]
    y-axis "stars" 46 --> 59
    line [47, 48, 49, 50, 51, 52, 53, 54, 55, 57, 56, 57, 58, 58]
```

2026-11-19 47 → 2026-12-18 58（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `840a1313a893` · [字段定义](../../DATASET.md)*
