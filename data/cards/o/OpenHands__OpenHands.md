# OpenHands/OpenHands

⭐ 94,557 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 agent 控制中心：统一运行与管理多个 AI 编码代理**

Agent Canvas 是一个自托管的开发者控制台，用于启动对话与自动化编码 agent 任务，如生成发布到 Slack 的报告、将 GitHub issue 自动拆解为任务。默认本地运行，可切换本地、Docker、VM、云等多种 agent 后端；内置 OpenHands agent，也支持通过 Agent-Client Protocol 接入 Claude Code、Codex、Gemini CLI 等第三方 agent。架构上由 OpenHands Agent Server（REST API）驱动，配合 Automation Server 支持定时与 webhook 触发；提供 npm 包、Docker 镜像与源码三种安装方式。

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

- 统一前端管理多个 agent 后端，可在本地/远程/云之间切换
- 支持任意 ACP 兼容 agent 与任意 LLM
- 自动化工作流集成 Slack、GitHub、Linear、Notion 等
- 支持单容器或多容器 Docker 沙箱隔离运行会话

## 适用场景

- 为团队自托管一套持续运行的编码 agent 服务
- 定时或通过 webhook 自动执行 issue 拆解、代码审查、依赖更新
- 在同一界面管理多个第三方编码 agent 与后端

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L6:  Run OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any ACP-compatible agent across local, remote, and clou
> L37: |**Use with any agent**|Use with OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any agent with Agent-Clien

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 91448 --> 94839
    line [92108, 92204, 92273, 92348, 92426, 91730, 92961, 93144, 93247, 93341, 93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94557]
```

2026-10-29 92,108 → 2026-12-01 94,557（+2,449）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a36e89cc7ca1` · [字段定义](../../DATASET.md)*
