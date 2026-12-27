# matiasbattocchia/open-bsp-api

⭐ 709 · TypeScript · Unlicense · 推送 2026-12-26 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**为企业和开发者统一接入 WhatsApp/Instagram/TikTok 消息与发布**

开源 Business Service Provider 平台，用 Deno 与 Postgres 构建、由 Supabase 托管，通过官方 WhatsApp 与 Instagram API 收发消息，支持发帖、评论回复、DM、分析、定时队列与自动评论转 DM。API 基于 PostgREST，每张表即端点；提供 webhook 事件推送（签名重试 12 小时）、CLI、n8n 节点、MCP server 与 Claude Code 插件。轻量 agents 支持内置 MCP/SQL/HTTP 工具，高级 agent（OpenAI SDK 等）需作为外部服务部署。另提供付费托管版（$0–$99/月按消息量计费）。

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

- 一个 API/MCP/CLI/UI 覆盖 WhatsApp、Instagram、TikTok 三渠道
- PostgREST 架构：每张表即 REST 端点，兼容 Supabase SDK
- 内置 MCP server 与 Claude Code 插件，agent 可读取并回复消息
- 多租户架构与 webhook 签名重试投递

## 适用场景

- 用 agent 自动回复 WhatsApp 客户消息
- 统一管理 Instagram/TikTok 发帖与评论
- 把社媒对话接入 n8n 自动化流程

## 场景标签

`工作流自动化` `聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A single API, MCP, CLI or UI for WhatsApp, Instagram and TikTok
> L12:  Open-source Business Service Provider. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡.
> L176: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 665 --> 691
    line [667, 669, 672, 673, 677, 678, 681, 684, 685, 686, 687, 688, 687, 688, 689, 689]
```

2026-11-28 667 → 2026-12-27 689（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `57f1cc21f9c3` · [字段定义](../../DATASET.md)*
