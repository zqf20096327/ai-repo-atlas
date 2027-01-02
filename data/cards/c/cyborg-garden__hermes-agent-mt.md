# cyborg-garden/hermes-agent-mt

⭐ 14 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cyborg-garden/hermes-agent-mt) · [官网](https://nimbleco.ai) · 组织维护

**多租户 fork 的个人 AI agent：跨群组隔离记忆并接入多平台**

NousResearch/hermes-agent 的多租户 fork，用于让一个 agent 服务多个群组与个人：保持各群组记忆隔离、执行群组访问策略，并可与 Swarm Map 配合。本体提供学习循环（从经验创建并改进技能）、持久记忆与会话检索、Telegram/Discord/Slack/WhatsApp/Signal 网关接入、cron 定时任务、子代理并行，以及本地/Docker/SSH/Modal/Daytona/Vercel Sandbox 六种终端后端。模型通过 Nous Portal、OpenRouter、OpenAI 或自建端点接入，用 `hermes model` 切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户：群组级记忆隔离与访问策略（本 fork 的差异点）
- 单一网关进程接入 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI
- 技能自创建与自我改进的学习循环，兼容 agentskills.io 开放标准
- 六种终端后端（本地/Docker/SSH/Modal/Daytona/Vercel Sandbox），支持 serverless 休眠

## 适用场景

- 让一个 agent 同时服务多个群组且互不串记忆
- 通过 Telegram 等消息平台远程指挥云上的 agent 干活
- 用自然语言设置每日报告、夜间备份等定时自动化任务

## 场景标签

`AI 助手` `Agent 记忆` `工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **🔀 Multi-tenant fork.** This is `hermes-agent-mt`, a fork of NousResearch/hermes-agent for running one agent acro
> L21: Use any model you want — Nous Portal, OpenRouter, OpenAI, your own endpoint, and many others. Switch with `hermes m
> L24:  Lives where you do Telegram, Discord, Slack, WhatsApp, Signal, and CLI — all from a single gateway process. Voice 

## 星数曲线

```mermaid
xychart-beta
    title "cyborg-garden/hermes-agent-mt 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3ff778f22a3a` · [字段定义](../../DATASET.md)*
