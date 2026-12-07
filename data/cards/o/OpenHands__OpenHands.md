# OpenHands/OpenHands

⭐ 95,020 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管编码 agent 控制中心：运行、切换与自动化日常开发任务**

Agent Canvas 是一个自托管的开发者控制中心，用于启动与编码 agent 的对话并自动化日常任务（如生成发布到 Slack 的报告、将 GitHub issue 分解为任务）。默认本地运行，可连接多种 agent 后端（Docker 容器、VM、公司基础设施、云端）。内置开源 OpenHands agent，也可接入 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等任何 ACP 兼容 agent。由 Agent Server（REST API）驱动，可配置自动化定时或 webhook 触发，支持接入 Slack、GitHub、Notion 等第三方服务。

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

- 支持 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 等任意 ACP 兼容 agent
- 后端可在本地、Docker、VM、云之间切换，支持多 Agent Server 并连接
- 自动化工作流按计划或 webhook 触发，集成 Slack/GitHub/Notion/Linear
- npm 全局安装或 Docker 镜像部署，支持单容器与多容器沙箱

## 适用场景

- 在服务器上常驻运行编码 agent，笔记本合盖也不中断
- 把 GitHub issue 自动拆解为任务并接入 Slack 通知
- 团队共享一台 Agent Server 做代码审查和依赖更新
- 同时运行多个 agent，各自隔离在独立容器中

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L28: Agent Canvas runs the open source OpenHands agent out-of-the-box, but can use third-party agents such as Claude Cod
> L195: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 91401 --> 95349
    line [91730, 92961, 93144, 93247, 93341, 93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020]
```

2026-11-07 91,730 → 2026-12-07 95,020（+3,290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d81008f6accd` · [字段定义](../../DATASET.md)*
