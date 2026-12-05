# OpenHands/OpenHands

⭐ 94,891 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**开发者自托管编码 agent 控制中心：运行与自动化 agent 任务**

Agent Canvas 是自托管的开发者控制中心，用于启动和管理编码 agent 的对话与自动化任务，如生成报告发布到 Slack、将 GitHub issue 分解为任务等。默认本地运行，可连接多种 agent 后端：本地进程、Docker 容器、虚拟机、公司基础设施或 OpenHands Cloud/Enterprise。开箱即用 OpenHands agent，也可运行 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等任何 ACP 兼容 agent。支持任意 LLM 接入，提供基于调度和 webhook 的自动化工作流。安装提供 npm 全局包、Docker 镜像与源码三种途径，前置依赖 Node.js 24+ 与 uv。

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

- 本地、Docker、VM、云端多种 agent 后端运行与切换
- 基于调度或 webhook 事件的自动化工作流，集成 Slack/GitHub/Linear/Notion
- 支持 OpenHands 及任意 Agent-Client Protocol (ACP) 兼容 agent
- 每个对话可运行在独立 Docker 容器中实现并发隔离

## 适用场景

- 让编码 agent 在云端服务器持续运行，笔记本合盖后任务不中断
- 定时或由 webhook 触发自动生成报告并发布到 Slack
- 把 GitHub issue 自动分解为任务并分派给 agent
- 团队共享一个 Agent Server 做代码审查和依赖更新

## 场景标签

`工作流自动化` `代码审查` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L24: OpenHands Agent Canvas turns your coding agents into a self-hosted, always-on engineering team. It's a developer co
> L195: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 91414 --> 95207
    line [92426, 91730, 92961, 93144, 93247, 93341, 93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891]
```

2026-11-02 92,426 → 2026-12-05 94,891（+2,465）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `290f8cd80206` · [字段定义](../../DATASET.md)*
