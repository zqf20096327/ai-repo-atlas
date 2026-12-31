# microsoft/agent-lightning

⭐ 19,389 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/agent-lightning) · [官网](https://microsoft.github.io/agent-lightning/) · 组织维护 · 中文 README

**让开发者以强化学习训练 AI agent 的轻量框架**

约 3,500 行代码的 agentic 强化学习训练框架：agent 通过其 API 代理以零代码修改接入训练回路，保留工具、上下文与控制流，交互被转为训练数据用于策略更新。架构由 Trainer（运行 verl 与 vLLM）、API Gateway、Rollout Controller 三组件构成，支持以 Kubernetes Job 方式运行 agent。提供数学推理、检索推理、编程 agent 等示例及完整训练管线（数据清洗、reward-hacking 防护）。安装依赖 CUDA 环境与 verl GPU 栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 9.0 天,年发版 7,49 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- agent 经代理接入训练回路，零代码修改
- 三组件架构：Trainer / API Gateway / Rollout Controller
- 原生支持 Kubernetes Job 运行 agent
- 提供 7 个示例场景（GSM8K、Search-R1、Coding Agent 等）

## 适用场景

- 用强化学习训练自己的编程 agent 并在 SWE-bench 类基准上评估
- 在不改动 agent 代码的情况下接入 RL 训练
- 在 Kubernetes 集群中规模化运行 agent 训练

## 场景标签

`强化学习` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  3,500-Line Lightweight Agentic RL Framework for Training Agents with Real Harnesses!
> L43: - **Trainer:** Runs `verl` and vLLM, builds training samples, and updates the policy.
> L44: - **API Gateway:** Proxies model requests and captures training data.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent-lightning 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18978 --> 19426
    line [19015, 19020, 19029, 19033, 19031, 19034, 19041, 19062, 19074, 19085, 19096, 19102, 19115, 19118, 19122, 19123, 19128, 19130, 19135, 19157, 19198, 19304, 19347, 19379, 19389]
```

2026-12-02 19,015 → 2026-12-31 19,389（+374）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9e89f8476a44` · [字段定义](../../DATASET.md)*
