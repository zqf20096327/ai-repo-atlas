# mobius-os/mobius

⭐ 48 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mobius-os/mobius) · [官网](https://www.mobius.you) · 组织维护

**自托管的个人 AI agent 工作台：运行 agent 并生成应用**

一个自托管工作区，作为运行 AI agent 的宿主与界面：web、手机与自有服务器上共享同一工作区，内含应用、记忆、技能与文件。核心机制包括跨会话记忆图谱、每日 Reflection 复盘、技能库、/goal 长期目标、定时任务、子代理委派时间线与队列。用户以自然语言描述即生成可安装到手机主屏的 mini-app，并可发布到内置 App Store、与团队共享 agent 池。运行需 Docker、域名及 Claude Code 或 ChatGPT (Codex) 账号，Caddy 提供 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话记忆、每日 Reflection 复盘与可安装技能库
- 对话式生成 mini-app，可安装到手机主屏并发布到 App Store
- /goal 目标、定时任务、子代理与队列等长时程任务机制
- 支持接入 Notion、Linear、GitLab、Stripe、Supabase 及远程 MCP 服务

## 适用场景

- 在自己服务器上运行一个随使用积累偏好的个人 agent
- 用对话描述需求并生成随身可用的小应用
- 定时生成晨报、日报等例行任务并事后审查执行记录
- 团队共享 agent 池协作并保留人工决策环节

## 场景标签

`AI 助手` `代码生成` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: Möbius is the harness and the interface for working with AI agents: a self-hosted workspace where apps, agents, mem
> L51: A usage limit parks the run and picks it back up on its own. An API key goes in through a secure input the model ne
> L89: **On your own server.** You need Docker, a domain name, and a Claude Code or ChatGPT (Codex) account:

## 星数曲线

```mermaid
xychart-beta
    title "mobius-os/mobius 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 42 --> 49
    line [43, 44, 45, 46, 47, 48, 48]
```

2026-12-01 43 → 2026-12-30 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6cfd182092fa` · [字段定义](../../DATASET.md)*
