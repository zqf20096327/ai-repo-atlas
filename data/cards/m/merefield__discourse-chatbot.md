# merefield/discourse-chatbot

⭐ 87 · Ruby · GPL-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/merefield/discourse-chatbot) · 个人维护

**Discourse 论坛的 RAG 聊天机器人插件，覆盖主题、聊天与客服**

以 Discourse 插件形式安装的 AI 聊天机器人：支持在主题帖、私信、聊天频道与聊天线程中对话，可基于本地论坛内容（嵌入向量+语义搜索）生成有依据的客服回答，也可调用 Wikipedia、新闻、Google 搜索、行情数据、数学计算等工具。通过 OpenAI 兼容端点接入 OpenAI、Anthropic、Google Gemini、xAI 及 Azure/代理服务，按信任级别配置工具白名单与访问配额。本地论坛搜索依赖 PostgreSQL pgvector 扩展，嵌入种子任务在大站点上可能持续数天；语义搜索不做逐请求权限校验，隐私依赖 benchmark_user 或 categories 策略控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于论坛内容的本地语义搜索（pgvector，1536 维嵌入契约）
- 通过 OpenAI 兼容 API 支持 OpenAI/Anthropic/Google Gemini/xAI 及 Azure、代理连接
- 按信任级别配置工具白名单与配额系统
- 支持视觉问答、图像生成/编辑与 OpenAI PDF 输入

## 适用场景

- 在 Discourse 社区为用户提供基于站内内容的客服问答
- 在聊天频道或私信中部署社区 AI 机器人
- 按成员信任级别或付费情况分配机器人使用额度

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
    x-axis ["2026-11-11", "2026-11-23", "2026-12-10"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-11 86 → 2026-12-10 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1b4dab1d96cb` · [字段定义](../../DATASET.md)*
