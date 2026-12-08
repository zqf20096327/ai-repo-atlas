# claroshq/claros

⭐ 50 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/claroshq/claros) · [官网](https://claros.org) · 组织维护

**开源自托管生命周期邮件引擎，AI 起草人工审批**

自托管的生命周期邮件引擎：用户用自然语言描述流程，LLM 在编译时将其转为确定性的执行计划，由确定性引擎按时序执行；AI 仅负责起草邮件内容，所有 AI 生成的邮件默认进入人工审批队列，并受链接白名单、禁用短语、每日 token 预算等约束。部署可选 Docker + Postgres（含 pgvector）或 Cloudflare Workers + D1，提供 HTTP API 与 MCP 服务器，支持单实例多产品隔离，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言流程一次性编译为确定性执行计划，AI 不参与时机、定向与发送
- AI 起草邮件默认进入人工审批队列，支持改写指令与按流自动放行
- 双后端部署：Docker + Postgres/pgvector 或 Cloudflare Workers + D1
- 每个安装内置 MCP 服务器，可从 Claude 等客户端审批队列、查询联系人

## 适用场景

- SaaS 产品的欢迎/激活/试用到期等生命周期邮件自动化
- AI 起草营销邮件但要求人工审核后才发送
- 用一个自托管实例管理多个产品的独立邮件流程
- 通过 MCP 客户端在对话中审批和管理邮件队列

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: An AI-native alternative to Customer.io, Loops, and Mautic. Flows are written in plain language, compiled once by an
> L30: **Your stack, your keys.** Emails go through your Resend or SMTP account, or Cloudflare Email Service for transacti
> L53: |`git clone https://github.com/claroshq/claros.git && cd claros` `docker compose run --rm install` `docker compose 

## 星数曲线

```mermaid
xychart-beta
    title "claroshq/claros 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-02 49 → 2026-12-08 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4effd3344597` · [字段定义](../../DATASET.md)*
