# merefield/discourse-chatbot

⭐ 87 · Ruby · GPL-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/merefield/discourse-chatbot) · 个人维护

**为 Discourse 论坛提供带 RAG 问答的 AI 聊天机器人插件**

Discourse 插件，为社区的话题、私信、聊天频道与线程提供 AI 机器人，可基于论坛自身内容生成客服式回答。通过嵌入索引实现本地论坛语义搜索，支持配置工具调用（搜索 Wikipedia、新闻、Google、行情数据、数学计算、图片理解与生成、PDF 输入）。按信任级别配置工具白名单与配额控制访问。嵌入索引不做逐请求可见性检查，存在敏感内容泄漏风险，README 提示以基准用户或分类范围限定权限。安装需走 Discourse 自托管插件流程，本地搜索依赖 PostgreSQL pgvector 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Google Gemini、xAI 及 Azure/OpenAI 兼容代理接入
- 基于论坛内容嵌入的本地语义搜索（RAG）
- 按信任级别配置工具白名单与用户配额
- 支持图片理解、图像生成、PDF 输入等多种工具

## 适用场景

- 让机器人基于社区内容回答站内客服问题
- 在话题与聊天频道中与用户对话交流
- 按用户信任级别或付费身份控制机器人使用量

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L4: # discourse-chatbot
> L38: * Supports OpenAI, Anthropic, Google Gemini, and xAI, plus Azure and OpenAI-compatible proxy connections.

## 星数曲线

```mermaid
xychart-beta
    title "merefield/discourse-chatbot 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-11-24 87 → 2026-12-23 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ef3be224570e` · [字段定义](../../DATASET.md)*
