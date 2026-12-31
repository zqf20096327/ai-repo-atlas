# EverMind-AI/Raven

⭐ 6,516 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/EverMind-AI/Raven) · [官网](https://raven.evermind.ai) · 组织维护 · 中文 README

**多智能体编排系统：生成 DAG 协调专门 agent 完成复杂任务**

Raven 定位为多智能体编排的宿主（Host Agent），将任务拆解为 DAG 并调度内置 agent（Raven-Research/Code/Design/Oncall）覆盖研究、编码、视觉设计与无人值守工作流。支持通过 ACP、CLI 或 OpenAI 兼容 API 接入 17 种第三方 agent，并经 Mira 路由发现预设。内置 EverOS 跨会话保持记忆与上下文；运行时自进化由独立工具 Raven Evolver 驱动，其 Curator 组件处于实验阶段，随仓库而非安装包分发。提供 install.sh/PowerShell 安装脚本与 Docker Compose 部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 DAG 编排多个专门 agent，内置四个开箱即用的 agent
- 通过 ACP、CLI、OpenAI 兼容 API 接入 17 种第三方 agent 预设
- 运行时自进化：Memory/Planning/Capability/Action 四模块可被 Curator 重写
- EverOS 跨会话携带记忆与上下文

## 适用场景

- 让 agent 团队从需求简报执行到交付完整项目成果
- 复杂问题的自主深度研究与结构化报告产出
- 数小时或整夜的无人值守实验与监控自动化

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23:  One Surface, All Agents: Raven generates DAGs and orchestrates multiple specialized agents for complex tasks.
> L27: **Built-in Agents: Raven-Research**, **Raven-Code**, **Raven-Design**, and **Raven-Oncall** support research, codin
> L153: Raven can connect to and orchestrate agents via ACP, CLI, or OpenAI-compatible APIs, with presets for 17 **third-p

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/Raven 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6367 --> 6529
    line [6380, 6393, 6408, 6415, 6423, 6433, 6446, 6464, 6474, 6477, 6483, 6491, 6432, 6440, 6448, 6451, 6458, 6467, 6477, 6480, 6483, 6484, 6487, 6491, 6494, 6512, 6516]
```

2026-12-02 6,380 → 2026-12-31 6,516（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `bd31f8b35f19` · [字段定义](../../DATASET.md)*
