# dodo-labs-ai/apive

⭐ 92 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**为编码 agent 提供团队知识检索的 MCP 记忆层**

把团队的 wiki、工单和聊天（Confluence、Jira、Notion、GitHub、Teams、本地文件夹）预先同步并切分为带出处的段落索引，编码 agent 通过 MCP 以关键词搜索、或配置嵌入模型后按语义搜索，返回最佳段落并附来源链接；文档变更时替换段落、删除时移除。开源版为 Apache-2.0、单机单用户、仅监听 127.0.0.1，无需生成模型；托管 Team Cloud 版提供团队共享工作区与 Memory 功能。提供 Claude Code/Codex 插件、Cursor 配置及通用 stdio MCP 服务器接入。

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

- 连接器预同步多来源，索引为带出处的段落供 agent 检索
- MCP 搜索默认关键词，可选 OpenAI/OpenRouter/Ollama 嵌入模型实现语义检索
- 每条结果引用文档并链接原始页面/工单/文件
- Claude Code/Codex 插件与通用 uvx MCP 服务器多种接入方式

## 适用场景

- 让编码 agent 回答问题时引用 Confluence/Jira 中的团队资料
- 在 Claude Code 或 Cursor 中检索文档站内容并给出出处链接
- 定时同步团队知识源，保持 agent 可检索内容最新

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L28:  document is split into source passages. Agents search them over MCP by
> L182: Apive sits between the systems where your team writes things down and the

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 91 --> 107
    line [106, 98, 97, 92, 92]
```

2026-12-07 106 → 2026-12-24 92（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2a696d0c86b8` · [字段定义](../../DATASET.md)*
