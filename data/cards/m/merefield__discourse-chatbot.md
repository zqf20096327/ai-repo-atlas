# merefield/discourse-chatbot

⭐ 87 · Ruby · GPL-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/merefield/discourse-chatbot) · 个人维护

**Discourse 论坛的 RAG 聊天机器人插件，服务社区问答与客服**

作为 Discourse 插件安装的 AI 聊天机器人，可在 Topic、私信、Chat 频道与 Chat 线程中对话，回答可基于论坛自身内容（本地语义搜索/RAG），并支持搜索 Wikipedia、新闻、Google 等可配置工具。通过各提供商的 OpenAI 兼容 API 接入 OpenAI、Anthropic、Google Gemini、xAI，支持 Azure 与兼容代理连接。按信任等级配置工具白名单与配额，支持图像理解、图像生成与 PDF 输入。本地搜索需 PostgreSQL pgvector≥0.5.1，嵌入种子在大站点上可能需数天，语义搜索不做逐请求权限校验，存在内容可见性权衡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Topic/私信/Chat 频道/Chat 线程四种对话入口，@mention 或直接回复触发
- 本地论坛语义搜索：嵌入策略可按 benchmark_user 或 categories 圈定范围
- 按信任等级的工具白名单与配额系统管理机器人访问
- 支持视觉理解、图像生成工具与 OpenAI PDF 输入

## 适用场景

- 让论坛机器人基于社区内容回答站内与客服问题
- 按会员信任等级或付费情况分配机器人使用配额
- 在 Chat 频道中提供一对一生成式客服支持

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L36: * Uses the tool-calling capabilities of OpenAI, Anthropic, Google Gemini, and xAI models through their OpenAI-compa
> L78: Local forum search requires PostgreSQL's `pgvector` extension, version 0.5.1 or newer. Most supported Discourse ins
> L97: Initially, Chatbot creates embeddings for all in-scope Posts and Topic titles so the bot can find forum information

## 星数曲线

```mermaid
xychart-beta
    title "merefield/discourse-chatbot 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-22 86 → 2026-12-21 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `686a86500d0a` · [字段定义](../../DATASET.md)*
