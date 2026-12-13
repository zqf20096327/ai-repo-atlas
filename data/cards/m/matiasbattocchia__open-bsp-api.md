# matiasbattocchia/open-bsp-api

⭐ 686 · TypeScript · Unlicense · 推送 2026-12-11 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管 WhatsApp/Instagram 消息平台，多租户且可接入 AI agent**

基于 Deno 与 Postgres（Supabase 托管）的多租户消息平台，通过 WhatsApp、Instagram 官方 API 收发消息并存入数据库，API 以 PostgREST 暴露，每张表即端点。支持 webhook 接收、Standard Webhooks 签名验证、12 小时重试。AI 部分：可创建轻量 agent（内置 MCP/SQL/HTTP 客户端、计算器工具）或对接外部 agent 协议（chat-completions/responses）；提供 MCP 服务器、Claude Code 插件、n8n 节点与 CLI。含托管版（免费到 $99/月四级套餐）与 License: Unlicense。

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

- PostgREST 形式的 API，每张表即一个端点，支持任意 Supabase SDK
- MCP 服务器（Streamable HTTP）提供 inbox/reply/publish/metrics 等工具
- 多租户架构与 OAuth 2.1 / API key 双认证（RLS 作用域）
- 轻量 agent 与外部 agent 解耦：支持 chat-completions 与 responses 协议

## 适用场景

- 企业统一管理 WhatsApp 与 Instagram 的客户消息收发
- 让 Claude/Cursor 等 MCP 客户端代读代回复消息
- 用 n8n 触发器把带完整上下文的对话交给 AI 节点处理
- 服务提供商以多租户方式向其他组织提供消息服务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Open-source WhatsApp and Instagram Business Platform
> L159: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L177: Create lightweight agents or connect to external, more advanced agents using

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 19 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 648 --> 689
    line [651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677, 678, 681, 684, 685, 686]
```

2026-11-14 651 → 2026-12-13 686（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `dff4eea4df8a` · [字段定义](../../DATASET.md)*
