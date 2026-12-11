# OpenHands/OpenHands

⭐ 95,256 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 agent 控制中心：管理多 agent 与自动化**

Agent Canvas 是面向开发者的自托管控制中心，用于启动与编码 agent 的对话并自动化日常任务（如生成报告推送 Slack、拆解 GitHub issue 为任务）。默认本地运行，可连接多个 agent 后端（Docker、VM、公司基础设施或 OpenHands Cloud）。开箱运行 OpenHands agent，也支持通过 ACP 协议接入第三方 agent。提供四种安装方式：npm 全局安装、Docker 沙箱、多 Docker 沙箱、源码运行；Node.js 24+ 与 uv 为前置条件。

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

- 支持 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 或任意 ACP 兼容 agent
- 后端可在本地、Docker、VM、云端间切换
- 自动化工作流可集成 Slack、GitHub、Linear、Notion，按计划或 webhook 触发
- OpenHands Agent Server 提供单机运行多 agent 的 REST API

## 适用场景

- 把编码 agent 部署为团队共享的代码审查与依赖更新服务
- 定时或按 webhook 事件自动执行日常开发任务
- 在本地与云后端之间切换管理多个 agent 会话

## 场景标签

`多智能体` `工作流自动化` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L6:  Run OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any ACP-compatible agent across local, remote, and clou
> L37: |**Use with any agent**|Use with OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any agent with Agent-Clien

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 93150 --> 95447
    line [93341, 93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647, 94745, 94820, 94891, 94949, 95020, 95105, 95256, 95256]
```

2026-11-12 93,341 → 2026-12-11 95,256（+1,915）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `688f53d00f9c` · [字段定义](../../DATASET.md)*
