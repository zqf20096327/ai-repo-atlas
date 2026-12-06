# matiasbattocchia/open-bsp-api

⭐ 678 · TypeScript · Unlicense · 推送 2026-12-05 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管多租户 WhatsApp/Instagram 消息平台，供企业与AI代理接入**

OpenBSP API 是一个自托管、多租户的消息平台，通过官方 WhatsApp 与 Instagram API 收发消息，数据存入 Supabase（Postgres）数据库，API 为 PostgREST 形式，每张表即一个端点。提供 webhook 接收、行插入发送的交互模型，支持多组织隔离、Embedded Signup 接入已有 WhatsApp Business 账号，并面向 Meta Business Partner 转型设计。AI 部分包括内置轻量代理（带 MCP/SQL/HTTP 客户端与计算器工具）、外部代理协议（chat-completions/responses）、MCP server 与 Claude Code 插件、CLI。许可为 Unlicense，另有按月计费的托管版本。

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

- PostgREST API：每张表即端点，支持 REST 与各语言 Supabase SDK
- 多租户架构与 webhook 收发消息机制
- 内置轻量代理工具（MCP/SQL/HTTP 客户端、计算器）与外部代理协议接入
- MCP server over Streamable HTTP，支持 OAuth 2.1 与 API key 两种认证

## 适用场景

- 自托管管理企业 WhatsApp 与 Instagram 客户消息
- 为外部 AI 代理提供消息收发与上下文读取通道
- 作为服务商向其他组织提供消息服务并转型 Meta Business Partner
- 通过 MCP 客户端（Claude/ChatGPT/Cursor）读取并回复消息

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L154: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L170: ### AI agents
> L183: > This project prioritizes a decoupled architecture between communication and

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 22 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 609 --> 684
    line [615, 641, 645, 647, 648, 650, 651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677, 678, 678]
```

2026-11-06 615 → 2026-12-06 678（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `835f287672af` · [字段定义](../../DATASET.md)*
