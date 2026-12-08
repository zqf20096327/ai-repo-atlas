# matiasbattocchia/open-bsp-api

⭐ 681 · TypeScript · Unlicense · 推送 2026-12-07 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管多租户 WhatsApp/Instagram 消息平台，供企业和 Agent 接入**

基于 Deno、Postgres/Supabase 构建的开源消息平台：通过 WhatsApp、Instagram 的官方 API 收发消息并存入数据库，API 以 PostgREST 形式暴露（每张表即端点）。支持多租户组织隔离、webhook 回调（Standard Webhooks 签名、失败重试 12 小时）、n8n 节点、CLI、以及 MCP server 与 Claude Code 插件供各类客户端读写消息与发布内容。提供 web.openbsp.dev 托管版与 Free 到 Business 的订阅方案；代理逻辑与通信层解耦，高级 Agent 需作为外部服务部署。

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

- PostgREST 式 API：每张表即端点，支持 REST 与 Supabase 多语言 SDK
- MCP server（Streamable HTTP）支持 OAuth 2.1 与 API key 两种认证
- 内置轻量 Agent 与 MCP/SQL/HTTP/Calculator 工具，外部 Agent 经 chat-completions/responses 协议接入
- 媒体处理：解读音频、图片、视频、PDF 等文档

## 适用场景

- 为我的业务自托管管理 WhatsApp 和 Instagram 消息
- 让 Claude 或 ChatGPT 通过 MCP 读取并回复我的消息、发布帖子
- 在 n8n 工作流里触发消息事件并让 AI 节点带上下文回复
- 作为服务商向其他组织提供消息接入服务，转型 Meta 解决方案提供商

## 场景标签

 · 领域:通信/消息平台 API

## 证据(README 行号)

> L159: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L204: The `mcp` Edge Function exposes an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 637 --> 685
    line [641, 645, 647, 648, 650, 651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677, 678, 681, 681]
```

2026-11-08 641 → 2026-12-08 681（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d9f599d442e4` · [字段定义](../../DATASET.md)*
