# OpenHands/OpenHands

⭐ 95,388 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管 coding agent 控制中心：运行与管理多个编码 agent**

Agent Canvas 是一个自托管的开发者控制中心，用于启动对话和自动化日常任务，如生成发布到 Slack 的报告、将 GitHub issue 分解为任务。默认在本地运行，可连接多个 agent 后端（本地、Docker 容器、VM、公司基础设施），开箱即用 OpenHands agent，也可接入 Claude Code、Codex、Gemini CLI 等 ACP 兼容第三方 agent。提供 npm 包与 Docker 镜像安装方式，支持定时与 webhook 触发的自动化工作流。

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

- 支持运行 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 等 ACP 兼容 agent
- 本地、Docker、VM、云端等多种后端环境间切换
- 定时或 webhook 触发的自动化，集成 Slack/GitHub/Linear/Notion
- 支持接入任意 LLM

## 适用场景

- 自托管管理团队和个人的编码 agent 会话
- 配置定时或事件触发的 agent 自动化任务
- 在多台机器/后端之间切换使用不同 agent

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L24: OpenHands Agent Canvas turns your coding agents into a self-hosted, always-on engineering team. It's a developer co
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 93231 --> 95517
    line [93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327]
```

2026-11-13 93,421 → 2026-12-12 95,327（+1,906）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a482711f1380` · [字段定义](../../DATASET.md)*
