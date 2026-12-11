# matiasbattocchia/open-bsp-api

⭐ 684 · TypeScript · Unlicense · 推送 2026-12-10 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管多租户 WhatsApp/Instagram/TikTok 消息平台，支持 AI agent**

基于 Deno 与 Postgres（Supabase）构建的开源消息平台：连接官方 WhatsApp 与 Instagram API 收发消息，存储在 Supabase 数据库，所有表经 PostgREST 直接暴露为 REST 端点。支持多租户组织隔离、webhook 通知（Standard Webhooks 签名、失败重试 12 小时）、媒体与文档处理，并内置轻量级 AI agent（MCP/SQL/HTTP 客户端工具）与 LLM 网关。提供 n8n 节点、CLI、Claude Code 插件与 MCP 服务器两种认证方式。定位为个人商家或向 Meta Business Partner 转型的服务商。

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

- PostgREST 架构：每张表即一个 API 端点，兼容任意 Supabase SDK
- MCP server over Streamable HTTP，支持 OAuth 2.1 与 API key 两种认证
- 轻量 agent 内置 MCP/SQL/HTTP 客户端与计算器工具，支持 chat-completions 与 responses 协议
- 通讯与 agent 逻辑解耦：高级 agent 以外部服务形式部署

## 适用场景

- 自托管统一管理 WhatsApp、Instagram、TikTok 与 Slack 的消息收发
- 通过 webhook 将新消息接入自己的自动化或 AI 回复流程
- 让 Claude/ChatGPT/Cursor 经 MCP 读取并代答各渠道消息
- 作为服务商向多个组织提供消息托管服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L159: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L177: Create lightweight agents or connect to external, more advanced agents using
> L188: > This project prioritizes a decoupled architecture between communication and

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 645 --> 687
    line [648, 650, 651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677, 678, 681, 684, 684]
```

2026-11-12 648 → 2026-12-11 684（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `96c57d92299f` · [字段定义](../../DATASET.md)*
