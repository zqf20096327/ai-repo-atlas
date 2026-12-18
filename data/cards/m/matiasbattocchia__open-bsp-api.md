# matiasbattocchia/open-bsp-api

⭐ 687 · TypeScript · Unlicense · 推送 2026-12-15 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**为企业和 Agent 提供统一的 WhatsApp/Instagram/TikTok 消息与发布 API**

开源商业服务平台（Business Service Provider）：以单一 REST API、MCP 服务器、CLI 或 Web UI 形式，接入 WhatsApp、Instagram、TikTok 的官方接口，提供收发私信、回复评论、发帖/快拍、指标分析、定时队列、评论自动转私信等功能。数据存于 Supabase/Postgres，每张表即一个 PostgREST 端点；内置轻量 agent 与外部 agent 协议（chat-completions/responses），并提供 Claude Code 插件与 n8n 节点。有托管版与自托管两种部署方式，托管版按消息量与存储分四级收费。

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

- 单一 API/MCP/CLI/UI 覆盖三个社媒平台的收发消息、发帖与分析
- 每张数据库表即 PostgREST 端点，可用任意 Supabase SDK 调用
- 内置 MCP 服务器（OAuth 2.1 与 API key 两种鉴权）供 Claude/ChatGPT/Cursor 等客户端读写消息
- 轻量 agent 带内置工具（MCP/SQL/HTTP 客户端、计算器），支持外部框架解耦部署

## 适用场景

- 统一管理多个组织的 WhatsApp/Instagram/TikTok 客户对话
- 让 AI agent 通过 MCP 工具代收代回复社媒消息
- 用 webhook 接收消息并接入 n8n 或自有系统自动化流程
- 定时队列发布帖子并跟踪账号与帖子指标

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A single API, MCP, CLI or UI for WhatsApp, Instagram and TikTok
> L12:  Open-source Business Service Provider. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡.
> L176: OpenBSP API is a multi-tenant platform that connects to the official WhatsApp
> L194: Create lightweight agents or connect to external, more advanced agents using

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 651 --> 691
    line [654, 655, 659, 660, 661, 663, 667, 669, 672, 673, 677, 678, 681, 684, 685, 686, 687, 688, 687]
```

2026-11-19 654 → 2026-12-18 687（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d95dfd7bff68` · [字段定义](../../DATASET.md)*
