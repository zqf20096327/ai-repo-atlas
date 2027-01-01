# asepindrak/wanie

⭐ 11 · JavaScript · MIT · 推送 2026-10-06 · [GitHub](https://github.com/asepindrak/wanie) · 个人维护

**自托管 WhatsApp/Telegram 消息 CRM，带 AI 自动回复**

以 npm CLI 包分发的自托管客户消息 CRM，整合 Next.js 仪表盘、Express API、Prisma、Socket.IO 与 whatsapp-web.js。支持 WhatsApp Web QR 与 Meta Cloud API 两种接入，多会话管理、媒体上传、webhook 与 REST API。CRM AI 工作区允许上传知识库文档（Markdown/PDF/DOCX 等），基于知识库生成回复草稿或守卫式自动回复，含防滥用冷却与每日回复上限，并通过 Telegram bot 支持远程管理与客户会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多会话 WhatsApp 管理（QR 配对）与 Meta Cloud API 官方通道接入
- CRM AI 工作区：知识库检索、草稿生成、守卫式自动回复与活动日志审计
- Telegram bot 双角色：管理员远程控制工具与非管理员客户会话通道
- API key 认证、OpenAPI 机器可读文档与工具注册，供 AI agent 调用

## 适用场景

- 把 WhatsApp 和 Telegram 客户咨询统一收进一个仪表盘接待
- 让 AI 基于上传的产品/价格文档自动回复常见客户问题
- 通过 Telegram bot 远程管理客服系统
- 为外部 AI agent 提供 OpenAPI 与 API key 的可编程接入

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: Wanie also includes a **CRM AI workspace** for customer support automation. You can upload knowledge-base documents
> L29: - CRM AI workspace with draft generation, auto-reply, knowledge-base search, automation logs, and safety guards.
> L137: npm i -g @adens/wanie

## 星数曲线

```mermaid
xychart-beta
    title "asepindrak/wanie 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-25 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8255ea503f7f` · [字段定义](../../DATASET.md)*
