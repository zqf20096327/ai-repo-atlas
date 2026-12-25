# nextlevelbuilder/goclaw

⭐ 3,746 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/nextlevelbuilder/goclaw) · [官网](https://goclaw.sh) · 组织维护 · 中文 README

**Go 编写的多租户 AI agent 网关，部署多 agent 团队**

以单个约 25MB Go 二进制形式提供的多租户 AI agent 网关：8 段 agent 流水线、三层记忆（会话/情景/知识图谱）、带 wikilink 与 BM25+pgvector 混合检索的 Knowledge Vault、agent 团队任务板与同步/异步委派。接入 20+ LLM 供应商与 7 个消息渠道（Telegram/Discord/Slack/Zalo/飞书/WhatsApp），含 5 层权限、AES-256-GCM 密钥加密、提示注入检测。标准版需 PostgreSQL 18 + pgvector，另有 SQLite 单机桌面版 GoClaw Lite（最多 5 个 agent）。许可为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 段 agent 流水线与 3 层记忆（工作/情景/语义）
- 20+ LLM 供应商统一适配器，按能力路由，Anthropic 原生 SSE 与提示缓存
- 多租户 PostgreSQL：每用户工作区、RBAC、加密 API 密钥
- 7 个消息渠道接入与 Webhook API

## 适用场景

- 在自托管服务器上部署多个带独立身份与工具的 agent
- 把 agent 接入 Telegram/Discord/Slack 等消息渠道
- 团队通过任务板与委派机制协作完成多 agent 编排

## 场景标签

`多智能体` `聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Multi-agent AI gateway built in Go. 20+ LLM providers. 7 channels. Multi-tenant PostgreSQL.
> L59: - **Agent Teams & Orchestration** — Shared task boards, inter-agent delegation (sync/async), 3 orchestration modes 
> L62: - **20+ LLM Providers** — Anthropic (native HTTP+SSE with prompt caching), OpenAI, OpenRouter, Requesty, Groq, Deep

## 星数曲线

```mermaid
xychart-beta
    title "nextlevelbuilder/goclaw 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3719 --> 3748
    line [3722, 3723, 3724, 3721, 3725, 3726, 3725, 3726, 3727, 3728, 3729, 3731, 3728, 3729, 3730, 3735, 3737, 3741, 3740, 3743, 3744, 3746, 3746]
```

2026-11-26 3,722 → 2026-12-25 3,746（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `537e0519c0c6` · [字段定义](../../DATASET.md)*
