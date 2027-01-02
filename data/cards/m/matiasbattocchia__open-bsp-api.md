# matiasbattocchia/open-bsp-api

⭐ 761 · TypeScript · Unlicense · 推送 2026-12-31 · [GitHub](https://github.com/matiasbattocchia/open-bsp-api) · [官网](https://web.openbsp.dev) · 个人维护

**给个人商家与服务商统一管理 WhatsApp/Instagram/TikTok 消息与发布的开源平台**

多租户商业服务平台，基于 Deno 与 Postgres（Supabase），将 WhatsApp、Instagram、TikTok（另含 Telegram、Slack）的消息、帖子、评论统一为数据库行：插入行即发送消息，Webhook 接收新消息（签名、12 小时重试）。提供 REST/Supabase SDK、MCP 服务器、CLI（npx 包）与 Web UI 四种访问方式，支持发帖排程、评论自动转 DM、WhatsApp 模板群发、账号指标。提供托管版（Free/Pro 计划，Pro $9/月），也可自托管。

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

- API/MCP/CLI/UI 四种入口共享同一账号与消息
- 内置 AI agents：轻量内置（MCP/SQL/HTTP/计算器工具）或经 chat-completions、responses 协议接入外部 agent
- 多租户与行级安全隔离，面向服务提供商场景
- 媒体处理：音频、图像、视频、PDF 等转为文本供 agent 使用

## 适用场景

- 在 Claude/ChatGPT/Cursor 中直接读取并回复三个平台的消息
- 通过 webhook 接入自有产品，为客户托管 WhatsApp/Instagram 账号
- 对联系人列表做 WhatsApp 模板营销群发
- 用 n8n 触发工作流，让 AI 节点带完整对话历史回复

## 场景标签

 · 领域:商业通信/社交平台管理

## 证据(README 行号)

> L14:  Open-source Business Service Provider. Built with Deno 🦕 and Postgres 🐘, powered by Supabase ⚡.
> L238: OpenBSP is a multi-tenant platform that connects accounts on WhatsApp,
> L254: - 🤖 **AI agents**: built in, or your own, with

## 星数曲线

```mermaid
xychart-beta
    title "matiasbattocchia/open-bsp-api 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 669 --> 769
    line [677, 678, 681, 684, 685, 686, 687, 688, 687, 688, 689, 709, 749, 756, 761, 761]
```

2026-12-04 677 → 2027-01-02 761（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f699603ac7fd` · [字段定义](../../DATASET.md)*
