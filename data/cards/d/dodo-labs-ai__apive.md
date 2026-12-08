# dodo-labs-ai/apive

⭐ 106 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**给 AI 编码 agent 提供团队知识检索与引用的记忆层**

开源版在本地运行：通过连接器预先同步 Confluence、Jira、Teams、Notion、GitHub 文档等团队知识源，将文档切分为 passage 并建立关键词与语义索引；agent 通过 MCP 搜索 passage 并获得来源引用，可按需打开整篇文档。增量同步只读取变更内容。语义搜索需自备 embedding 模型 API key 或本地运行；无生成模型。开源版为单用户、仅监听本机，多团队共享与 Memory 功能在计划中的云端版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 连接器同步 Confluence/Jira/Teams/Notion/GitHub 等知识源并增量更新
- 文档切分为 passage，agent 经 MCP 搜索并附来源引用
- 关键词检索可用，语义检索需配置 embedding 模型（OpenAI/OpenRouter 或 Ollama）
- 提供 Claude Code 与 Codex 插件，支持 agent 自动化安装

## 适用场景

- 让编码 agent 检索团队 wiki 与工单中的决策和约定并给出出处
- 本地同步团队文档并保持索引与源内容一致
- 给 agent 提供 passage 级检索以避免整篇文档占用上下文

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L12: Search for AI agents over everything your team writes down. Your docs,
> L35:  document is split into source passages. Agents search them over MCP by
> L143: Apive sits between the systems where your team writes things down and the

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 105 --> 107
    line [106, 106]
```

2026-12-07 106 → 2026-12-08 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2e499c181194` · [字段定义](../../DATASET.md)*
