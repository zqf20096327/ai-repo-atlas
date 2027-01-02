# aijacob/hollr

⭐ 5 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aijacob/hollr) · 个人维护

**自托管全渠道客服工单台，内置可执行操作的 AI 助手**

单二进制文件的自托管客服支持台：将网站聊天、邮件（IMAP/SMTP）、WhatsApp、Instagram、Messenger、Telegram 与 API 通道汇聚到共享收件箱，提供自动分配、SLA 策略、CSAT 调查、帮助中心、客户门户、报告与 REST API/Webhooks。AI 部分默认关闭，开启后可自动回复、执行自定义 HTTPS 操作、连接 MCP 工具、为坐席生成草稿，并在工具调用留痕后强制转人工。全界面支持阿拉伯语从右到左与双向实时翻译，数据默认存于内嵌 SQLite，Postgres 可选，无需 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 + 内嵌 SQLite，无 Redis 依赖，docker compose 亦可部署
- AI 助手可调用自定义 HTTPS 端点（JSON Schema 描述）与 MCP 服务器工具
- 支持 OpenAI、Anthropic 及任何 OpenAI 兼容模型，含 Ollama/LM Studio 本地部署
- 完整阿拉伯语 RTL 界面、双向实时翻译与阿语拼写感知搜索

## 适用场景

- 把 WhatsApp/Instagram 等社媒渠道的客户咨询汇入一个收件箱管理
- 用本地模型让 AI 先行回复客户问题并执行查订单等操作
- 阿拉伯语客服团队需要 RTL 界面和双向翻译
- 按 SLA 策略与自动分配规则管理客服团队工作量

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10:  Hollr is an open-source, self-hosted customer support desk.
> L119: AI is optional and off until you switch it on. Bring any model: OpenAI, Anthropic, or anything OpenAI-compatible, 

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/hollr 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-24 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `52a3398cc5ee` · [字段定义](../../DATASET.md)*
