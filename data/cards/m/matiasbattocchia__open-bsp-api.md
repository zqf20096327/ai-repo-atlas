# matiasbattocchia/open-bsp-api

⭐ 756 · TypeScript · Unlicense · 推送 2026-12-30 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**给商家与 agent 提供统一收发 WhatsApp/Instagram/TikTok 消息的 API**

开源的多租户 Business Service Provider 平台，基于 Deno 与 Postgres 构建，托管版运行在 Supabase。核心机制是把消息、帖子、评论、分析等数据存入 Postgres，通过 PostgREST 让每张表成为 REST 端点，配 webhook（Standard Webhooks 签名、失败重试 12 小时）做事件推送。同一能力以四种形态交付：REST API、MCP server（OAuth 2.1 与 API key 两种认证）、CLI 与 Claude Code 插件；内置轻量 agent 支持 chat-completions/responses 协议，高级 agent（OpenAI SDK、Google ADK）需部署为外部服务。托管版有 Free/Pro 两档计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PostgREST 架构：每张数据库表即一个 REST 端点，可用任意 Supabase SDK 调用
- MCP server 暴露 status/inbox/reply/publish/metrics/query/change 等 11 个工具，支持 OAuth 与 API key 认证
- Webhook 带签名校验，失败投递重试 12 小时
- 提供 n8n 社区节点与 Claude Code 插件

## 适用场景

- 统一管理 WhatsApp、Instagram、TikTok 的私信与评论回复
- 让 Claude/Cursor 等 MCP 客户端代读代回社媒消息
- 通过 webhook 把消息事件接入自己的自动化流程
- 向其他企业提供消息服务，转型 Meta Business Partner

## 场景标签

 · 领域:开发者工具/API 服务

## 证据(README 行号)

> L3:  A single API, MCP, CLI or UI for WhatsApp, Instagram and TikTok
> L180: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L216: > This project prioritizes a decoupled architecture between communication and

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 664 --> 764
    line [672, 673, 677, 678, 681, 684, 685, 686, 687, 688, 687, 688, 689, 709, 749, 756]
```

2026-12-02 672 → 2026-12-31 756（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `63cd4ee9c340` · [字段定义](../../DATASET.md)*
