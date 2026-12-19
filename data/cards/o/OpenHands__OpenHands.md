# OpenHands/OpenHands

⭐ 95,833 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**面向开发者的自托管编码 Agent 控制中心**

Agent Canvas 是一个自托管的前端控制中心，用于启动和管理编码 agent 及自动化任务：默认内置开源 OpenHands agent，也可接入 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等任何符合 ACP 协议的第三方 agent。后端可在本地、Docker、VM、云服务器之间切换，agent 可在调度或 webhook 事件触发下运行，并与 Slack、GitHub、Linear、Notion 等第三方服务集成。由 OpenHands Agent Server（REST API）驱动，支持按仓库分工的多仓库架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 63,461 位贡献者
- 涨星:近 1 天 **+101**(自 20261016 起算)
- 安装:npm 包 `@openhands/agent-canvas` 月下载 17,530

## 能力要点

- 支持 OpenHands、Claude Code、Codex、Gemini CLI、Pi、OpenCode 及任意 ACP 兼容 agent
- 后端可切换：本地、Docker 容器、VM、远程 Agent Server 或 OpenHands Cloud
- 自动化工作流按计划或 webhook 触发，集成 Slack/GitHub/Linear 等
- 提供 npm 包安装与 Docker 沙箱两种启动方式，支持每会话独立容器隔离

## 适用场景

- 在自托管环境中统一管理多个编码 agent 会话与后端
- 把 GitHub issue 自动分解为任务或定时生成报告推送到 Slack
- 为团队部署共享的代码审查/依赖更新 agent 服务

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L28: Agent Canvas runs the open source OpenHands agent out-of-the-box, but can use third-party agents such as Claude Cod
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 93648 --> 96031
    line [93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640, 95775, 95833]
```

2026-11-20 93,846 → 2026-12-19 95,833（+1,987）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `abf2e7e9e2ea` · [字段定义](../../DATASET.md)*
