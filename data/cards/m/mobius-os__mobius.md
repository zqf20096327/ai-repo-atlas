# mobius-os/mobius

⭐ 47 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mobius-os/mobius) · [官网](https://www.mobius.you) · 组织维护

**自托管的个人 AI agent 工作区，对话即可构建应用**

Möbius 是一个自托管工作区，将应用、agent、记忆、技能、文件与源码整合在同一界面，可在网页、手机与自有服务器上运行。核心机制包括：跨会话的记忆系统、夜间 Reflection 自动复盘、可浏览安装的 Skills，以及 /goal 跨轮持续推进、定时任务、子 agent 委派（Claude/Codex）与排队消息。通过自然语言对话即时构建 mini-app 并可发布到 App Store。自托管需 Docker、域名及 Claude Code 或 Codex 账户，采用 git clone 部署，Caddy 配置 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述即构建 mini-app，并以 PWA 形式装到手机主屏
- Memory/Reflection/Skills 机制：跨会话记忆、夜间复盘、技能沉淀
- /goal 目标拆解、定时任务、Subagents 委派与消息队列
- 接入 Notion、Linear、GitLab、Stripe、Supabase 与远程 MCP 服务

## 适用场景

- 在自己服务器上运行一个随使用逐渐了解我的个人 AI agent
- 对话描述需求，让 agent 直接构建并持续迭代小型应用
- 与团队共享 agent 池协作，仅将需要决策的事项上报

## 场景标签

`AI 助手` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your portal to the world of AI agents. A chatbot answers; an agent does the work. Möbius is the home for yours: on 
> L20: Möbius is the harness and the interface for working with AI agents: a self-hosted workspace where apps, agents, mem
> L89: **On your own server.** You need Docker, a domain name, and a Claude Code or ChatGPT (Codex) account:

## 星数曲线

```mermaid
xychart-beta
    title "mobius-os/mobius 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-25 43 → 2026-12-24 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2266b3c7cecf` · [字段定义](../../DATASET.md)*
