# OpenHands/OpenHands

⭐ 94,647 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/OpenHands/OpenHands) · [官网](https://openhands.dev) · 组织维护

**自托管的编码 Agent 控制中心：本地/远程/云端统一运行与自动化**

OpenHands Agent Canvas 是一个自托管的开发者控制中心，用于启动与编码 Agent 的对话并自动化日常工程任务（如生成报告发布到 Slack、把 GitHub issue 分解为任务）。默认在本地运行，可连接多种 Agent 后端（本地、Docker、VM、公司基础设施、OpenHands Cloud/Enterprise）。内置开源 OpenHands agent，也支持通过 ACP 协议接入 Claude Code、Codex、Gemini CLI、Pi、OpenCode 等第三方 Agent；支持定时/webhook 触发的自动化工作流，与 Slack、GitHub、Notion 等服务集成，可配置任意 LLM。提供 npm 全局安装、Docker 沙箱、多 Docker 沙箱与源码四种运行方式。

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

- 支持 OpenHands、Claude Code、Codex、Gemini、Pi、OpenCode 及任意 ACP 兼容 Agent
- 后端可在本地、Docker、VM、远程与云端间切换，不丢失会话焦点
- 定时或 webhook 触发的自动化，集成 Slack/GitHub/Linear/Notion
- 本地默认仅绑定 loopback，带 session key 注入与 DNS-rebinding 防护

## 适用场景

- 把日常开发任务交给编码 Agent 自动执行
- 让团队共享一个 Agent Server 做代码审查与依赖更新
- 用定时/webhook 自动化生成报告并发布到 Slack
- 将 GitHub issue 自动分解为任务

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  The self-hosted developer control center for coding agents and automations.
> L6:  Run OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, or any ACP-compatible agent across local, remote, and clou
> L195: Agent Canvas is powered by the OpenHands Agent Server, a REST API for running multiple agents on a single machine.

## 星数曲线

```mermaid
xychart-beta
    title "OpenHands/OpenHands 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 91439 --> 94938
    line [92204, 92273, 92348, 92426, 91730, 92961, 93144, 93247, 93341, 93421, 93467, 93523, 93606, 93665, 93759, 93846, 93922, 93962, 94075, 94165, 94336, 94414, 94461, 94498, 94557, 94647]
```

2026-10-30 92,204 → 2026-12-02 94,647（+2,443）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `a81eb7c43710` · [字段定义](../../DATASET.md)*
