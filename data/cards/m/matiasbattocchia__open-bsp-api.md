# matiasbattocchia/open-bsp-api

⭐ 677 · TypeScript · Unlicense · 推送 2026-12-02 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**自托管多租户 WhatsApp/Instagram/TikTok 消息平台，供 AI agent 读写**

以 Deno 与 Postgres（Supabase）构建的消息平台：通过官方 WhatsApp、Instagram 与 TikTok API 收发消息，数据存入 Supabase 数据库，API 为 PostgREST 形式（每张表即端点）。支持多租户组织隔离、webhook 外部集成、内置轻量 agent（MCP/SQL/HTTP 客户端等工具）并可对接外部 agent 框架。另提供 MCP server、Claude Code 插件、n8n 节点与 CLI。含托管收费版本，可自托管部署。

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

- 多租户架构，数据按组织隔离（RLS）
- 内置轻量 agent 与 MCP/SQL/HTTP 客户端工具，支持 chat-completions、responses 协议
- MCP server 通过 Streamable HTTP 暴露 11+ 个工具（收件箱、回复、发布、指标等）
- 提供 Claude Code 插件、官方 n8n 社区节点与 npx CLI

## 适用场景

- 自托管管理企业和客户的 WhatsApp、Instagram 消息
- 让 AI 助手通过 MCP 读取并代答社媒私信
- 用 n8n 工作流响应来消息并自动回复
- 面向其他机构提供消息服务的 Meta 方案服务商转型

## 场景标签

 · 领域:通信/营销自动化

## 证据(README 行号)

> L5:  Self-hostable, multi-tenant, AI-agent ready. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡
> L154: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L172: Create lightweight agents or connect to external, more advanced agents using

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 609 --> 683
    line [625, 629, 615, 641, 645, 647, 648, 650, 651, 652, 653, 654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677]
```

2026-11-01 625 → 2026-12-04 677（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `a673f13dcd20` · [字段定义](../../DATASET.md)*
