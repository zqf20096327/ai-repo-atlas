# matiasbattocchia/open-bsp-api

⭐ 669 · TypeScript · Unlicense · 推送 2026-11-29 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管的 WhatsApp/Instagram/TikTok 多租户消息平台，可接 AI agent**

基于 Deno 与 Postgres（Supabase）的多租户消息平台，通过官方 WhatsApp 与 Instagram API 收发消息，数据存入 Supabase 数据库，API 以 PostgREST 形式暴露，每张表即一个端点。支持 webhook 接收、媒体处理（音频/图像/视频/PDF）、内置轻量 agent（MCP/SQL/HTTP 客户端等工具）与外部 agent 协议（chat-completions、responses）。提供 Claude Code 插件、MCP server、n8n 节点与 CLI；面向自用企业或转型 Meta Business Partner 的服务商，另有托管付费版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户架构，支持多组织隔离与数据导出迁移
- MCP server 支持 OAuth 2.1 与 API key 两种认证，工具带读写注解
- 内置轻量 agent 提供 MCP/SQL/HTTP 客户端与计算器工具
- 提供 Claude Code 插件、n8n 社区节点与 npx CLI

## 适用场景

- 自托管管理企业 WhatsApp/Instagram 客服消息
- 让 Claude Code 或 MCP 客户端代读代回消息
- 用 n8n 工作流对接收到的消息做自动回复
- 作为服务商向多个组织提供消息托管服务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Self-hostable, multi-tenant, AI-agent ready. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡
> L154: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 22 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 610 --> 674
    line [620, 623, 625, 629, 615, 641, 645, 647, 648, 650, 651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 669]
```

2026-10-29 620 → 2026-12-01 669（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b3f4bafbed72` · [字段定义](../../DATASET.md)*
