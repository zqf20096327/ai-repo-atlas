# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**面向开发者的云原生事件驱动多智能体 AI 系统框架**

RockBot 是构建多智能体 AI 系统的框架，agent 之间仅通过基于主题的 pub/sub 消息总线（RabbitMQ，本地开发可用进程内总线）通信，无共享内存、无进程内运行 LLM 生成的代码。仓库内含主 agent（聊天、记忆、技能、定时任务、子 agent）、研究/顾问 MCP 服务器、A2A 网关、Blazor 聊天 UI 与 CLI 等。关键机制包括三层记忆、经验学习技能系统（BM25 召回、dream 优化）、Kubernetes 临时 Pod 隔离脚本执行、最小权限设计（agent 仅持有 LLM 密钥）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件驱动架构：agent 通过 RabbitMQ/进程内消息总线通信，进程隔离
- 三层记忆系统（会话/长期/工作）与经验学习技能系统（BM25 召回、dream 优化）
- 脚本在临时 Kubernetes Pod 中隔离执行，LLM 生成代码不与宿主同进程
- MCP 服务器代理、A2A v1 HTTP 网关、服务统一 BM25 搜索

## 适用场景

- 搭建多 agent 协作的自主 AI 系统并通过消息总线协调任务
- 需要隔离运行 LLM 生成代码以限制权限与故障影响
- 将 agent 接入 MCP 工具生态并通过 A2A 协议对外委派任务
- 在容器化分布式环境中独立扩展推理与工具组件

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An event-driven autonomous agent framework.
> L9: RockBot is a framework for building **multi-agent AI systems** where agents communicate exclusively through a messag
> L13: Each agent is an isolated process that reacts to messages, invokes tools, calls LLMs, delegates work to other agent

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-27", "2026-11-29", "2026-12-06"]
    y-axis "stars" 33 --> 41
    line [34, 37, 38, 39, 40, 40]
```

2026-11-06 34 → 2026-12-06 40（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `37a068eb90f3` · [字段定义](../../DATASET.md)*
