# dodo-labs-ai/apive

⭐ 92 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**为 AI agent 提供团队知识检索的 MCP 记忆层**

开源（Apache-2.0）的单机知识索引服务：通过连接器同步 Confluence、Jira、Teams、Notion 等团队文档源，把文档切分为带出处的段落并建立关键词/语义索引；编码 agent 通过 MCP 搜索段落并获得原文链接，支持按计划增量同步与删除清理。开源版单用户、仅监听 127.0.0.1、无账号认证、不记录会话；团队共享的云版在规划中。通过 Docker Compose 运行，为 Claude Code、Codex、Cursor 提供 agent 集成。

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

- 连接器同步 Confluence/Jira/Notion/GitHub/Teams 等来源并增量更新
- 段落级检索带原文引用，agent 可展开前后文或整篇文档
- 关键词搜索默认可用，配置嵌入模型后支持语义搜索（OpenAI/OpenRouter/Ollama）
- 通过 MCP 服务与 Claude Code/Codex/Cursor 集成

## 适用场景

- 让编码 agent 在会话中检索团队 wiki、工单和聊天记录并给出出处
- 把公开文档站同步为 agent 可引用的知识库
- 替代让 agent 逐个查询各工具的上下文膨胀做法

## 场景标签

`Agent 记忆` `RAG` `语义搜索` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L28:  document is split into source passages. Agents search them over MCP by
> L38: - **Runs on your machine.** The open-source edition is Apache-2.0 and
> L176: Apive sits between the systems where your team writes things down and the

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 96 --> 107
    line [106, 98, 97, 97]
```

2026-12-07 106 → 2026-12-19 97（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a0a3cac91cc0` · [字段定义](../../DATASET.md)*
