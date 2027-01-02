# Paul-Taiwo/openlisten

⭐ 10 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Paul-Taiwo/openlisten) · 个人维护

**自托管社媒品牌/关键词监控工具，AI 分诊并推送提醒**

Openlisten 是一个免费、自托管的社交聆听工具，监控 X、Hacker News、GitHub、Bluesky、Reddit、RSS 与 Lobsters 上关于你产品的讨论。核心机制包括：用自有 X API v2 key 增量抓取并去重、带月度花费上限；AI 分诊给帖子打相关性分与标签（bug、feature request、投诉、线索等）；每日简报与告警发送至 Slack、Discord、Linear 或邮件；内置 MCP server 供 Claude、Codex 等 agent 查询提及内容。用户自带 LLM key（OpenAI、Anthropic 或本地 Ollama），数据留在自己服务器。通过 Docker Compose 部署，包含 app、worker、Postgres 与 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 分诊与标签：relevance 分数加 8 类标签（bug、lead、complaint 等）
- 自带 LLM：支持 OpenAI、Anthropic 或本地 Ollama
- 内置 MCP server，agent 可搜索提及、读简报、建 Linear issue
- Spike 告警检测公众 pile-on，附带 surge 模式与花费上限

## 适用场景

- 监控品牌或产品名在 X、HN、Reddit 等平台的提及
- 用 AI 过滤噪音帖子，只处理相关的 bug 报告与客户线索
- 接收每日简报和 Slack/Discord/Linear 实时告警
- 让编码 agent 通过 MCP 查询提及并创建工单

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L10: Openlisten is a free, self-hosted tool that watches where people talk about your product: X first, plus Hacker News
> L31: - **AI triage:** relevance score plus labels: bug, feature_request, complaint, question, lead, praise, competitor_m
> L36: - **MCP server** so agents can search mentions, read briefs and create Linear issues (see Use it from Claude or Cod

## 星数曲线

```mermaid
xychart-beta
    title "Paul-Taiwo/openlisten 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `98ae1cfdb0d3` · [字段定义](../../DATASET.md)*
