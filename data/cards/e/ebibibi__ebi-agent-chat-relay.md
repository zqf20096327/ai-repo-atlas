# ebibibi/ebi-agent-chat-relay

⭐ 68 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ebibibi/ebi-agent-chat-relay) · 个人维护 · 中文 README

**统一控制台：在一个界面并行运行与监督多个编码 agent**

通过驱动官方 agent CLI（作为子进程）的中继服务，把 Claude Code、OpenAI Codex、本地模型、pi 与 AG-UI agent 集中在同一会话层管理。提供网页控制台（支持 Entra ID/Google/OIDC/通行密钥登录）、Discord 与 Microsoft Teams 三种前端；支持会话中途切换后端并交接对话记录，manager agent 可向更廉价模型的子 agent 委派任务，各会话在独立 git worktree 中运行避免冲突。要求 Python 3.12+，使用既有登录凭证、不经手 API key。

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

- 多前端：网页控制台、Discord、Microsoft Teams 可同时由一个进程服务
- 多 harness：按会话切换 agent CLI，切换时交接对话 transcript 而非重启
- manager/worker 委派与配额展示（Claude 与 Codex 分开计量）
- 每会话独立 git worktree，多 agent 并行不互相覆盖

## 适用场景

- 在网页或手机上集中监督多个编码 agent 的会话
- 让贵模型拆解任务并委派给廉价模型的子 agent 执行
- 把编码 agent 接入团队的 Teams 租户或个人 Discord 服务器

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One cockpit for all your coding agents.** Run Claude Code, OpenAI Codex, local models, pi and
> L150: The relay drives the **official CLIs** as subprocesses, so every agent keeps its own tools, skills,
> L43: |📱 **Multi-frontend**|Discord, Microsoft Teams or the dedicated web console — use one, or all of them at once from 

## 星数曲线

```mermaid
xychart-beta
    title "ebibibi/ebi-agent-chat-relay 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-23"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 68]
```

2026-11-24 67 → 2026-12-23 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3a1bb5b62b87` · [字段定义](../../DATASET.md)*
