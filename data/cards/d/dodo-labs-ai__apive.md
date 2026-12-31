# dodo-labs-ai/apive

⭐ 92 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**为编码 agent 提供团队知识检索的 MCP 记忆层**

Apive 是面向编码 agent 的本地知识索引与检索服务：通过连接器预先同步 Confluence、Jira、Teams、Notion、文档站等来源，把文档切分为带出处的段落并建立索引，agent 经 MCP 按关键词检索（配置嵌入模型后可按语义检索），结果附原文链接。提供 Claude Code/Codex 插件、Cursor 配置及通用 stdio MCP server。开源版单机单用户、仅监听本机、无账号认证，且不区分相互矛盾的来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接器预同步多来源并增量更新（文档变更替换、删除移除）
- 段落级检索避免整篇文档撑爆上下文，每条结果附出处链接
- 关键词检索无需模型 API key；可选 OpenAI/OpenRouter/Ollama 嵌入模型启用语义检索
- 提供 Claude Code/Codex 插件、Cursor MCP 配置与通用 uvx apive-mcp 接入方式

## 适用场景

- 让编码 agent 回答问题时引用团队 wiki、工单与聊天记录
- 统一索引分散在 Confluence/Jira/Notion 中的团队知识供 agent 搜索
- 本地单机部署，索引公开文档站并要求 agent 给出带链接的回答

## 场景标签

`Agent 记忆` `RAG` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L28:  document is split into source passages. Agents search them over MCP by
> L194: Apive sits between the systems where your team writes things down and the
> L230: - The open-source edition runs for one person on one machine. It has no

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-31"]
    y-axis "stars" 91 --> 107
    line [106, 98, 97, 92, 92]
```

2026-12-07 106 → 2026-12-31 92（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a11a67f4a869` · [字段定义](../../DATASET.md)*
