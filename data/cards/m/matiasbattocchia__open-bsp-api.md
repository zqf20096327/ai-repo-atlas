# matiasbattocchia/open-bsp-api

⭐ 749 · TypeScript · Unlicense · 推送 2026-12-29 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**为企业和 agent 提供统一的 WhatsApp/Instagram/TikTok 消息与发布 API**

多租户商业消息平台：通过官方 WhatsApp、Instagram API 收发消息，支持 Instagram/TikTok 发帖、评论回复、DM、定时任务与分析，数据存于 Supabase 数据库，API 即 PostgREST 表端点。交付形态包括 REST API、MCP server（Streamable HTTP，OAuth 2.1 或 API key 鉴权）、CLI（npx 安装）、n8n 社区节点与 Claude Code 插件。内置轻量 agent 可挂 MCP/SQL/HTTP 客户端与计算器工具，架构上要求高级 agent 以外部服务部署（chat-completions/responses 协议）。提供托管版（按消息量分四档收费）与自托管部署。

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

- REST/MCP/CLI/n8n/Claude Code 插件五种接入方式
- Webhook 按标准签名投递，失败重试 12 小时
- 内置轻量 agent 支持 chat-completions/responses 协议与 MCP/SQL/HTTP 工具
- 托管版与自托管同一代码库，免费档每月 5k 条消息

## 适用场景

- 用统一 API 管理多个组织在三个社交平台的私信与评论
- 让 Claude/ChatGPT/Cursor 通过 MCP 收发和查看消息
- n8n 工作流里让 AI 节点带着完整会话上下文自动回复
- 以 Meta Business Partner 方案向其他企业提供消息服务

## 场景标签

 · 领域:社交/消息平台集成

## 证据(README 行号)

> L12:  Open-source Business Service Provider. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡.
> L229: The `mcp` Edge Function exposes an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 661 --> 757
    line [669, 672, 673, 677, 678, 681, 684, 685, 686, 687, 688, 687, 688, 689, 709, 749]
```

2026-12-01 669 → 2026-12-30 749（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `437870d643cd` · [字段定义](../../DATASET.md)*
