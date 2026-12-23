# dodo-labs-ai/apive

⭐ 92 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/dodo-labs-ai/apive) · [官网](https://apive.dev) · 组织维护

**为编码 agent 提供团队知识检索的 MCP 记忆层**

开源的 agent 知识检索层：连接器把 Confluence、Jira、Teams、Notion、文档站点等来源同步到本地索引，文档切分为带出处的段落，编码 agent 通过 MCP 搜索关键词或语义（可选嵌入模型）并回链原文。本地版单用户、仅监听 127.0.0.1、无认证，需 Docker Compose 运行；无需生成模型。另有托管 Team Cloud Edition 在筹备中，提供共享工作区与 Memory。安装走 git clone + docker compose，agent 侧通过 Claude Code 插件、Codex 插件或 uvx apive-mcp 接入。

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

- 连接器同步 Confluence/Jira/Teams 等来源，只读取增量变更
- 文档切分为段落，MCP 搜索并回链来源页/工单/文件
- 关键词搜索，选配嵌入模型（OpenAI/OpenRouter/Ollama）后支持语义搜索
- 提供 Claude Code/Codex 插件及通用 MCP stdio 服务器

## 适用场景

- 让编码 agent 回答团队 wiki、工单和聊天中的问题并附出处
- 把公开文档站点接入 agent 作为可引用知识源
- 按计划自动同步团队知识，保持索引与来源一致

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Search for AI agents over everything your team writes down. Your docs,
> L28:  document is split into source passages. Agents search them over MCP by
> L178: Apive sits between the systems where your team writes things down and the

## 星数曲线

```mermaid
xychart-beta
    title "dodo-labs-ai/apive 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 91 --> 107
    line [106, 98, 97, 92, 92]
```

2026-12-07 106 → 2026-12-23 92（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1ba1ccba8412` · [字段定义](../../DATASET.md)*
