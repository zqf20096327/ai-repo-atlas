# merefield/discourse-chatbot

⭐ 87 · Ruby · GPL-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/merefield/discourse-chatbot) · 个人维护

**为 Discourse 论坛提供带 RAG 检索的 AI 聊天机器人插件**

Discourse 插件，在论坛的 Topic、私信、Chat 频道与 Chat 线程中提供 AI 对话，可通过本地论坛内容（Post/标题嵌入 + 语义检索）生成有依据的客服式回答。内置可配置工具：论坛搜索、Wikipedia/新闻/Google 搜索、股市行情、数学表达式求值、图片问答与图片生成、PDF 输入。通过各家的 OpenAI 兼容端点接入模型，按信任等级配置工具白名单与配额；本地搜索需 PostgreSQL pgvector 扩展（0.5.1+），嵌入 seeding 对大型站点可能耗时数天。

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

- 在 Topics/私信/Chat 频道/Chat 线程中响应 @mention 或直接回复
- 基于论坛内容的嵌入与语义搜索（RAG），支持 benchmark_user 与 categories 两种范围策略
- 按信任等级配置内置工具白名单与访问配额
- 支持 vision 问答、图像生成/编辑与 OpenAI PDF 输入

## 适用场景

- 为 Discourse 社区搭建基于站内内容的客服问答机器人
- 让会员在论坛帖子和聊天频道中直接与 AI 对话
- 按会员信任等级或付费状态控制 AI 使用额度

## 场景标签

`聊天机器人` `RAG` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L16: * Can provide customer-support answers grounded in your community content; see Building a technical support chatbot
> L64: * Chatbot natively supports OpenAI, Anthropic, Google Gemini, and xAI through their OpenAI-compatible endpoints, in
> L75: Local forum search requires PostgreSQL's `pgvector` extension, version 0.5.1 or newer. Most supported Discourse ins

## 星数曲线

```mermaid
xychart-beta
    title "merefield/discourse-chatbot 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-23", "2026-12-02"]
    y-axis "stars" 84 --> 88
    line [85, 86, 87, 87]
```

2026-10-30 85 → 2026-12-02 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5240a4fc9d40` · [字段定义](../../DATASET.md)*
