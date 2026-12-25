# OpenHands/OpenHands

⭐ 96,286 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 agent 控制中心：管理运行多种 agent 与自动化**

Agent Canvas 是面向开发者的自托管控制中心，用于启动对话和自动化日常任务（如生成报告推送 Slack、自动将 GitHub issue 拆解为任务）。默认本地运行，可连接多种 agent 后端：本地、Docker、VM、企业基础设施或 OpenHands Cloud。内置 OpenHands agent 开箱即用，也支持 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等任何 ACP 兼容 agent。通过 Agent Server REST API 运行多个 agent，配合 Automation Server 实现定时与 webhook 触发。提供 npm 全局包、Docker 镜像、源码运行三种安装路径。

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

- 统一前端切换本地/远程/云多后端运行 agent
- 支持 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 等 ACP 兼容 agent
- 自动化工作流集成 Slack、GitHub、Linear、Notion，支持定时与 webhook 触发
- 可选用 Docker 沙箱隔离每个对话的执行环境

## 适用场景

- 自托管管理团队共享的代码审查与依赖更新 agent
- 搭建定时/事件触发的开发自动化流程
- 在同一界面切换使用多种第三方编码 agent

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L6:  Run OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any ACP-compatible agent across local, remote, and clou
> L37: |**Use with any agent**|Use with OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any agent with Agent-Clien

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 94141 --> 96481
    line [94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640, 95775, 95833, 95884, 95941, 96040, 96134, 96196, 96286]
```

2026-11-26 94,336 → 2026-12-25 96,286（+1,950）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1defea827973` · [字段定义](../../DATASET.md)*
