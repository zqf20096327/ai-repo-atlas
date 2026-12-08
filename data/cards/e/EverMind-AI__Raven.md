# EverMind-AI/Raven

⭐ 6,433 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/EverMind-AI/Raven) · [官网](https://raven.evermind.ai) · 组织维护

**多智能体编排平台：协调多个 agent 完成复杂任务**

Raven 是一个多智能体编排系统，以 Host Agent 身份将内置与第三方 agent 组成 DAG 工作流。内置 Raven-Research、Raven-Code、Raven-Design、Raven-Oncall 四个 agent，分别承担研究、编码、视觉设计与无人值守自动化。架构上把 agent 循环拆为 Memory/Planning/Capability/Action 四个策略模块，实验性的 Curator 工具对 harness 做验证后迭代改进；EverOS 提供跨会话记忆。安装支持脚本、Docker 容器与源码方式，通过 ACP、CLI 或 OpenAI 兼容 API 接入 17 种第三方 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个界面编排多个专项 agent，自动生成任务 DAG
- 内置研究、编码、设计、值守自动化四个 agent
- ACP/CLI/OpenAI 兼容 API 三种方式接入第三方 agent，含 17 个预设
- 实验性 Curator 对 agent harness 做验证后迭代更新

## 适用场景

- 让多个专项 agent 协作完成从需求到交付的完整项目
- 长时间无人值守跑实验与优化任务
- 接入自己已有的 agent 统一编排与调度
- 用 Curator 持续改进某个 agent 的工作策略

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23:  One Surface, All Agents: Raven generates DAGs and orchestrates multiple specialized agents for complex tasks.
> L153: Raven can connect to and orchestrate agents via ACP, CLI, or OpenAI-compatible APIs, with presets for 17 **third-p

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/Raven 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6083 --> 6464
    line [6114, 6146, 6159, 6181, 6191, 6197, 6216, 6226, 6239, 6252, 6263, 6275, 6286, 6291, 6306, 6322, 6330, 6343, 6355, 6364, 6380, 6393, 6408, 6415, 6423, 6433, 6433]
```

2026-11-08 6,114 → 2026-12-08 6,433（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `95042f0d6e49` · [字段定义](../../DATASET.md)*
