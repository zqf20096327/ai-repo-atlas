# OpenHands/OpenHands

⭐ 96,196 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管编码 agent 控制中心：运行与自动化 AI 开发任务**

Agent Canvas 是面向开发者的自托管控制中心，用于运行 OpenHands、Claude Code、Codex、Gemini CLI 等 ACP 兼容编码 agent，并将日常任务自动化（如生成报告发布到 Slack、分解 GitHub issues 为任务）。默认本机运行，可切换本地、Docker、VM、云等多种 agent 后端；提供 npm 全局安装、Docker 沙盒、源码三种部署路径，通过 REST API 的 Agent Server 管理多个 agent 会话，支持定时与 webhook 触发的自动化流程。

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

- 运行 OpenHands 及 Claude Code、Codex、Gemini CLI 等 ACP 兼容 agent
- 本地、Docker、VM、云后端之间切换而不丢失焦点
- 与 Slack、GitHub、Notion 等第三方服务集成并支持定时/webhook 自动化
- Agent Server REST API 支持单机运行多个 agent

## 适用场景

- 在本地或云服务器上持续运行编码 agent 处理任务
- 把 GitHub issues 自动拆解为任务并集成到工作流
- 定时运行生成报告并发布到 Slack

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L6:  Run OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any ACP-compatible agent across local, remote, and clou
> L197: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 93962 --> 96399
    line [94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95327, 95388, 95446, 95507, 95587, 95640, 95775, 95833, 95884, 95941, 96040, 96134, 96196]
```

2026-11-25 94,165 → 2026-12-24 96,196（+2,031）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `79f2e6e67dd2` · [字段定义](../../DATASET.md)*
