# EverMind-AI/Raven

⭐ 6,480 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/EverMind-AI/Raven) · [官网](https://raven.evermind.ai) · 组织维护 · 中文 README

**多智能体编排与自进化框架：组织内置及第三方 agent 协作完成任务**

Raven 定位为多智能体编排系统（Host Agent），生成 DAG 并协调多个专用 agent 执行复杂任务。内置四个 agent（Research/Code/Design/Oncall）覆盖研究、编码、视觉设计与无人值守自动化；运行时将 agent 循环拆分为 Memory/Planning/Capability/Action 四个模块，由 Curator 迭代改写并通过验证后安装。支持通过 ACP、CLI 或 OpenAI 兼容 API 接入 17 个第三方 agent 预设；依赖 EverOS 跨会话保持记忆与上下文。安装脚本与 Docker 路径均需 Git。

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

- 生成 DAG 并编排多个专用 agent 的多智能体工作流
- 运行时自进化：Curator 改写四个策略模块，变更经验证后安装
- 接入 17 个第三方 agent（ACP/CLI/OpenAI 兼容 API）
- 提供多智能体编排基准与各 agent 的领域基准评测

## 适用场景

- 让多个专用 agent 按共享工作流协作完成复杂项目
- 自动化实验、优化与持续监控的无人值守流程
- 在一个界面统一接入和调度多个第三方 agent

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L23:  One Surface, All Agents: Raven generates DAGs and orchestrates multiple specialized agents for complex tasks.
> L153: Raven can connect to and orchestrate agents via ACP, CLI, or OpenAI-compatible APIs, with presets for 17 **third-p

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/Raven 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6271 --> 6511
    line [6291, 6306, 6322, 6330, 6343, 6355, 6364, 6380, 6393, 6408, 6415, 6423, 6433, 6446, 6464, 6474, 6477, 6483, 6491, 6432, 6440, 6448, 6451, 6458, 6467, 6477, 6480]
```

2026-11-24 6,291 → 2026-12-23 6,480（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9bd14718670c` · [字段定义](../../DATASET.md)*
