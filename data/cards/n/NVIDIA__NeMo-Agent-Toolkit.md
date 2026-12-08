# NVIDIA/NeMo-Agent-Toolkit

⭐ 2,724 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit) · [官网](https://docs.nvidia.com/nemo/agent-toolkit/latest/) · 组织维护

**NVIDIA 开源的 AI agent 开发与优化工具库，供开发者构建团队化 agent**

NVIDIA 开源的 Python 库，面向开发 agent 工作流的开发者，提供框架无关的 agent 接入层：与 LangChain、LlamaIndex、CrewAI、Semantic Kernel、Google ADK 等框架配合使用。核心机制包括工作流级 profiling（从 agent 到单 token）、运行时可观测性追踪、离线评测系统、超参与 prompt 自动优化、强化学习微调，并支持 MCP 与 A2A 协议、FastMCP 发布为 MCP server。可选依赖按框架分组安装。README 顶部声明项目已 End-of-Life，不再接受贡献或更新。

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

- 框架无关接入 LangChain/LlamaIndex/CrewAI/Semantic Kernel/Google ADK
- profiling 到 token 级、运行时追踪与离线评测系统
- 超参与 prompt 自动优化器及 RL 微调
- 支持 MCP、A2A 协议，可用 FastMCP 发布工作流为 MCP server

## 适用场景

- 为现有 agent 工作流接入性能分析与可观测性
- 离线评测并优化 agent 的 prompt 与超参配置
- 将 agent 工作流发布为 MCP server 供他人调用
- 构建分布式多 agent 团队（A2A 协议）

## 场景标签

`Agent 框架` `LLM 可观测性` `模型评测` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L21: *NVIDIA NeMo Agent Toolkit adds intelligence to AI agents across any framework—enhancing speed, accuracy, and decis
> L36:  - 🧩 **Framework Agnostic:** Work side-by-side with agentic frameworks to add the instrumentation necessary for obs
> L40: - 📈 **Agent Insights:** Utilize NeMo Agent Toolkit instrumentation to better understand how your agents function at

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NeMo-Agent-Toolkit 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2665 --> 2728
    line [2670, 2694, 2700, 2702, 2704, 2707, 2708, 2710, 2712, 2711, 2712, 2713, 2715, 2714, 2715, 2716, 2719, 2723, 2722, 2723, 2723]
```

2026-11-07 2,670 → 2026-12-08 2,723（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4a712c0b2f8e` · [字段定义](../../DATASET.md)*
