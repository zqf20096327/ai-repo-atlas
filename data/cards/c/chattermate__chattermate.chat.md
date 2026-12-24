# chattermate/chattermate.chat

⭐ 208 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/chattermate/chattermate.chat) · [官网](https://chattermate.chat) · 组织维护

**开源 AI 客服聊天机器人平台，支持人工接管与多渠道接入**

基于 FastAPI 的自托管客服平台：AI 机器人从知识库回答客户咨询，复杂对话在共享收件箱中转交人工，渠道覆盖网站、WhatsApp、Instagram、Messenger、Telegram、Slack、SMS 与邮件。核心机制包括可视化工作流编排、对话中采集并量化销售线索并推送 HubSpot/Pipedrive、AI 生成可审核的公开帮助中心、通过 MCP 服务器调用外部工具，以及分级自治（L1-L3）的 AI 工单调查，配只读 SQL 连接器等代码级护栏。模型自选（OpenAI/Claude/Gemini 等）或任意 OpenAI 兼容端点，可使用免费托管服务或自行部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享收件箱统一管理 AI 与人工对话，支持 @提及内部备注与上下文感知转人工
- MCP 工具接入：agent 可在对话中查询订单、调用内部 API，平台本身也可经 MCP 管理
- AI 工单调查分三级自治（记录/建议/执行），SQL 连接器结构上只读并强制 LIMIT
- 多模型自选并支持任意 OpenAI 兼容端点，可随时切换不需改代码

## 适用场景

- 电商/Shopify 店铺用机器人自动回答订单与物流咨询
- SaaS 团队将 AI 无法处理的对话转人工并统一在收件箱跟进
- 从知识库自动生成公开 FAQ 帮助中心
- 客服对话中采集销售线索并同步到 CRM

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: > **Open-source AI customer support platform with human handoff.** ChatterMate is an open source AI chatbot that an
> L33: ChatterMate is a **no-code AI customer support platform** that enables businesses to provide **24/7 customer servic

## 星数曲线

```mermaid
xychart-beta
    title "chattermate/chattermate.chat 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 177 --> 210
    line [179, 180, 181, 183, 186, 188, 189, 190, 192, 193, 194, 196, 198, 199, 200, 202, 203, 204, 205, 206, 208, 208]
```

2026-11-25 179 → 2026-12-24 208（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `36a5dc78fdbe` · [字段定义](../../DATASET.md)*
