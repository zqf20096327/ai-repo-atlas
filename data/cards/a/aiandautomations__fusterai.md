# aiandautomations/fusterai

⭐ 27 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/aiandautomations/fusterai) · [官网](https://fusterai.com/) · 组织维护

**自托管 AI 客服工单系统：共享收件箱+AI 回复草稿**

基于 Laravel 12 + React 19 的开源客服工单系统，MIT 许可、自托管部署。功能包括共享收件箱（IMAP/SMTP）、可嵌入在线聊天、WhatsApp Business、客户自助门户、SLA 与 CSAT 模块、审计日志与 REST API。AI 部分：新工单自动生成基于知识库（pgvector RAG）的回复草稿、自动打标签与优先级、会话摘要；内置 MCP 服务器供外部 agent 读写工单。不配置 API key 时除 AI 外功能完整可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个新工单自动生成基于知识库的 AI 回复草稿（pgvector RAG）并流式输出
- 内置 MCP 服务器，Claude Code/Cursor 等外部 agent 可读取和更新工单
- 支持 Anthropic、OpenAI 及任意 OpenAI 兼容 API（Ollama/OpenRouter/LM Studio）
- 模块化扩展机制，内置 SLA、CSAT、路由、客户门户四个模块

## 适用场景

- 自托管搭建客服工单系统，替代按席位收费的 SaaS
- 让 AI 根据企业知识库为客服生成回复草稿初稿
- 通过 MCP 让内部 agent 自动查询和处理工单
- 通过邮件、在线聊天、WhatsApp 多渠道统一收客诉

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L17: - **AI in the core, not a paid add-on.** Every new ticket gets an AI reply draft (using your knowledge base), autom
> L181: Yes. Leave the API key empty and AI features stay off; the rest of the helpdesk works fully.

## 星数曲线

```mermaid
xychart-beta
    title "aiandautomations/fusterai 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 22 --> 28
    line [23, 24, 26, 27, 27]
```

2026-12-03 23 → 2027-01-01 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b0677db87653` · [字段定义](../../DATASET.md)*
