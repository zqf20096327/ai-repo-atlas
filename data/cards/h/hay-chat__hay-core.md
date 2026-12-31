# hay-chat/hay-core

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/hay-chat/hay-core) · [官网](https://hay.chat/) · 组织维护

**自托管电商 AI 客服系统：可执行查单、退款等操作**

自托管的 AI 客户支持软件，面向 Shopify/WooCommerce 等电商店铺。AI agent 基于店铺文档与 Playbook 工作流处理咨询，并通过 MCP 插件实际执行订单查询、退款、订单更新等动作；置信度不足时转人工，退款/取消/折扣类操作可设人工审批。支持网站聊天组件、WhatsApp、Instagram DM、Messenger 与邮件渠道，内置解析率等分析，数据管理声明符合 GDPR。自托管经 Docker Compose 单机部署，嵌入向量始终使用 OpenAI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 插件执行订单查询、退款、订单更新等实际操作
- 三层 AI 编排管线（感知/检索/执行）与三阶段响应护栏
- 多渠道接入：网页聊天、WhatsApp、Instagram DM、邮件
- 置信度不足自动转人工并保留完整会话上下文

## 适用场景

- 让客服机器人直接处理电商查单、退款、改单请求
- 为店铺文档构建知识库并用向量检索回答咨询
- 在 WhatsApp/Instagram 等渠道接入统一 AI 客服

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: Hay.chat is self-hosted AI customer support software. Its AI agents resolve customer requests instead of just answer
> L19: Hay.chat lets businesses deploy AI agents that handle customer support 24/7 across multiple channels. Agents are gr

## 星数曲线

```mermaid
xychart-beta
    title "hay-chat/hay-core 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-06 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `410d869cb4ac` · [字段定义](../../DATASET.md)*
