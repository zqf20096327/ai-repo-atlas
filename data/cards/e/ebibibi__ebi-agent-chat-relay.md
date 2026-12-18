# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 组织维护 · 中文 README

**为开发者提供统一控制台，并行运行和管理多个编码 agent**

以子进程方式驱动官方 agent CLI（Claude Code、Codex、本地模型、pi、AG-UI），通过 Web 控制台、Discord 或 Microsoft Teams 前端统一交互。会话各自运行在独立 git worktree 中，支持按会话切换后端并交接对话记录，支持 manager/worker 多 agent 委派与配额分摊，提供决策卡片、REST API、定时任务与 CI 等待。需 Python 3.12+ 与 uv，且需用户已登录至少一个 agent CLI，relay 本身不接触 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多前端：Web 控制台、Discord、Microsoft Teams 可同时由一个进程服务
- 多后端：按会话切换 Claude Code/Codex/本地模型/pi/AG-UI，切换时交接对话记录
- 并行隔离：每会话独立 git worktree、会话注册表、资源声明与 AI Lounge
- manager/worker 委派：强模型管理、便宜模型干活，配额仪表与并发上限

## 适用场景

- 在手机或桌面的一个界面里同时跟踪多个编码 agent 会话
- 让强模型拆解任务并委派给订阅额度内的便宜模型执行
- 多个 agent 并行操作同一仓库且互不覆盖工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L113: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L186: No Discord, no Teams, no bot token: just the web console. You need Python 3.12+,

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-18"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 68]
```

2026-11-19 67 → 2026-12-18 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9b9f78194edb` · [字段定义](../../DATASET.md)*
