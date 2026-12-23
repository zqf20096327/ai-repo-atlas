# OpenHands/OpenHands

⭐ 96,134 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 agent 控制中心与自动化平台**

Agent Canvas 是一个自托管的开发者控制中心，用于启动和运行编码 agent 及自动化任务。它默认本地运行，可连接多种 agent 后端（本地、Docker、VM、公司基础设施或 OpenHands Cloud），内置 OpenHands agent 并支持 Claude Code、Codex、Gemini CLI 等 ACP 兼容第三方 agent。提供定时任务与 webhook 触发的自动化，可集成 Slack、GitHub、Notion 等服务。架构上由 OpenHands Agent Server（REST API）驱动，本仓库负责前端与本地栈编排。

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

- 自托管运行 agent：本地、Docker、VM 或云后端可切换
- 支持 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 等 ACP 兼容 agent
- 定时/webhook 自动化，集成 Slack、GitHub、Linear、Notion
- 多 Docker 沙箱模式，每个会话独立容器运行

## 适用场景

- 在服务器上常驻运行编码 agent，笔记本合盖后任务继续执行
- 将 GitHub issue 自动分解为任务并推送报告到 Slack
- 团队共享 Agent Server 做代码评审与依赖更新
- 在隔离沙箱中并发运行多个 agent 会话

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L24: OpenHands Agent Canvas turns your coding agents into a self-hosted, always-on engineering team. It's a developer co
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 93870 --> 96339
    line [94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640, 95775, 95833, 95884, 95941, 96040, 96134]
```

2026-11-24 94,075 → 2026-12-23 96,134（+2,059）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2e17e1552297` · [字段定义](../../DATASET.md)*
