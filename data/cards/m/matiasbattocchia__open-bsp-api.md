# matiasbattocchia/open-bsp-api

⭐ 689 · TypeScript · Unlicense · 推送 2026-12-23 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**给企业和代理服务商统一收发管理 WhatsApp/Instagram/TikTok 消息的 API 平台**

基于 Deno、Postgres 与 Supabase 构建的多租户商业通讯平台：将三个社交平台的发帖、评论、私信、排程、分析、广告等能力统一为 REST API（PostgREST 数据库直出）、MCP 服务器、CLI 与 Claude Code 插件四种访问方式；消息以数据库行形式存取，webhook 推送并带签名校验。轻量 agent 可调用 MCP/SQL/HTTP 等内置工具，也可通过 chat-completions、responses 协议接入外部 agent；托管版按消息量与存储分四档收费。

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

- 一个 API/MCP/CLI/UI 覆盖 WhatsApp、Instagram、TikTok 的消息与发布
- MCP 服务器提供 status/inbox/reply/publish/metrics/query/change 等工具
- webhook 事件带完整对话上下文与 Standard Webhooks 签名，失败重试 12 小时
- 轻量 agent 内置 MCP/SQL/HTTP/calculator 工具，外部 agent 走 chat-completions/responses 协议

## 适用场景

- 把社媒私信和评论统一接进自己的客服或 CRM 流程
- 让 Claude Code 或 n8n 自动读取并回复客户消息
- 给多个客户组织做代运营，向 Meta Business Partner 转型

## 场景标签

 · 领域:社媒通讯/开发者API

## 证据(README 行号)

> L3:  A single API, MCP, CLI or UI for WhatsApp, Instagram and TikTok
> L12:  Open-source Business Service Provider. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡.
> L176: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 661 --> 691
    line [663, 667, 669, 672, 673, 677, 678, 681, 684, 685, 686, 687, 688, 687, 688, 689, 689]
```

2026-11-26 663 → 2026-12-25 689（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ab430071b35a` · [字段定义](../../DATASET.md)*
