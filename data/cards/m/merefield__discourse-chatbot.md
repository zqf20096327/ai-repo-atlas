# merefield/discourse-chatbot

⭐ 87 · Ruby · GPL-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/merefield/discourse-chatbot) · 个人维护

**为 Discourse 论坛提供带 RAG 问答的 AI 聊天插件**

以 Discourse 插件形式安装，为论坛的 Topics、私信、Chat 频道与 Chat threads 提供可对话的 AI bot，可基于站内内容（Posts 与 Topic 标题的向量索引）做客户支持问答。通过各模型的 OpenAI 兼容端点接入四家提供商及代理/Azure 连接；按信任等级配置工具白名单与配额，内置搜索论坛、Wikipedia、新闻、图片生成/编辑、vision、数学求值等工具；嵌入索引依赖 PostgreSQL 的 pgvector 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 站内内容 RAG：对 Posts 与 Topic 标题建立嵌入索引，语义搜索与 Discourse 关键词搜索可混合
- 支持 Topics/私信/Chat 频道/Chat threads 多种对话入口与 @提及触发
- 按信任等级的工具白名单与配额系统管理访问
- 提供 vision 工具与图像生成/编辑工具，支持 OpenAI PDF 输入设置

## 适用场景

- 在 Discourse 论坛中让 bot 基于社区内容回答客户支持问题
- 让会员在 Chat 频道或帖子中 @提及 bot 进行问答
- 按信任等级或付费会员差异化分配 bot 使用配额

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L16: * Can provide customer-support answers grounded in your community content; see Building a technical support chatbot
> L33: * Uses the tool-calling capabilities of OpenAI, Anthropic, Google Gemini, and xAI models through their OpenAI-compa
> L64: * Chatbot natively supports OpenAI, Anthropic, Google Gemini, and xAI through their OpenAI-compatible endpoints, in

## 星数曲线

```mermaid
xychart-beta
    title "merefield/discourse-chatbot 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-20"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-21 86 → 2026-12-20 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9b06a0cca5e0` · [字段定义](../../DATASET.md)*
