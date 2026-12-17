# AgentBull/open-ankole

⭐ 234 · Elixir · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AgentBull/open-ankole) · [官网](https://ankole.agentbull.com/) · 组织维护 · 中文 README

**自托管企业 Agent Harness：在 Slack/Teams/飞书等渠道运行持久化 AI Agent**

基于 Elixir/OTP 的自托管 Agent 运行平台：由 Harness 维护跨模型调用的公司状态，提供 Company Brain（从对话、文件、Agent 写入中学习并保留来源与历史的共享知识层）、Virtual Actor 会话运行时（唤醒、checkpoint、休眠、恢复）、以及通过 AIGateway 路由 LLM/embedding/rerank 请求。Agent 经 Slack、Teams、飞书、钉钉、企业微信、Telegram、Discord 等适配器接入，控制面、Worker 与数据均可自托管。面向需要在公司内部部署并管理 Agent 的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Company Brain：每条声明保留来源、时间、持有者、置信度与受众
- Virtual Actor 会话可唤醒、checkpoint、休眠、故障恢复并接受实时干预
- Elixir/OTP 控制面 + Bun/TypeScript Agent Computer Worker + Rust kernel
- Slack/Teams/飞书/钉钉/企业微信等 10 个渠道适配器

## 适用场景

- 在企业内部自托管接入公司聊天渠道的 AI Agent
- 让 Agent 执行行业研究、产品选型、数据分析等长期决策工作
- 按组织权限控制知识可见性并审计 Agent 行为

## 场景标签

`数据分析` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **OpenAnkole is a self-hosted, open-source alternative to Claude Tag.** Mention your Agent in Slack, Teams, or Feish
> L46: OpenAnkole runs each active session as an addressable Virtual Actor. The actor can wake, receive messages, checkpoi
> L69: The Elixir/OTP control plane owns durable decisions for Principal/AuthZ, SignalsGateway, Schedule, Actor Runtime, J

## 星数曲线

```mermaid
xychart-beta
    title "AgentBull/open-ankole 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 212 --> 237
    line [214, 219, 222, 223, 224, 229, 230, 231, 232, 233, 234, 235, 234, 234]
```

2026-11-19 214 → 2026-12-17 234（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d83415fffdd7` · [字段定义](../../DATASET.md)*
