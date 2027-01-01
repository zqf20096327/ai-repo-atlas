# merefield/discourse-chatbot

⭐ 87 · Ruby · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/merefield/discourse-chatbot) · 个人维护

**Discourse 论坛 RAG 聊天机器人插件，覆盖主题/私信/聊天客服**

以 Discourse 插件形式安装的 AI 聊天机器人，可在 Topics、私信、Chat 频道与线程中响应 @mention 或直接回复，并基于论坛内容做 RAG 回答（客服场景）。通过各 provider 的 OpenAI 兼容端点调用工具（本地论坛搜索、Wikipedia、新闻、数学计算、图像理解与图像生成、PDF 输入），按信任级别配置工具白名单与访问配额。本地搜索依赖 PostgreSQL pgvector 扩展（≥0.5.1），嵌入需后台任务生成，大站点种子化需数天；语义搜索不做每请求可见性校验，存在内容泄露需自行配置防护。不接受 PR，仅通过 GitHub issue 反馈。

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

- 在 Topics/私信/Chat 频道与线程中对话，支持 @mention 触发与自动回复
- 基于论坛嵌入的本地 RAG 搜索，可混合 Discourse 关键词搜索与语义搜索
- 工具按信任级别白名单配置，含搜索、视觉问答、图像生成、市场数据等
- 内置配额系统，按信任级别/付费状态控制访问量

## 适用场景

- 为 Discourse 社区搭建基于站内内容的客服问答机器人
- 让论坛成员在主题与聊天频道中直接向 AI 提问站内问题
- 按会员信任等级差异化控制机器人使用额度与可用工具

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L19: * Can provide customer-support answers grounded in your community content; see Building a technical support chatbot
> L36: * Uses the tool-calling capabilities of OpenAI, Anthropic, Google Gemini, and xAI models through their OpenAI-compa
> L78: Local forum search requires PostgreSQL's `pgvector` extension, version 0.5.1 or newer. Most supported Discourse ins

## 星数曲线

```mermaid
xychart-beta
    title "merefield/discourse-chatbot 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-02 87 → 2027-01-01 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9767a98783fa` · [字段定义](../../DATASET.md)*
