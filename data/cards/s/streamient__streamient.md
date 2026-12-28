# streamient/streamient

⭐ 49 · JavaScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/streamient/streamient) · [官网](https://streamient.com) · 组织维护

**为 AI 工具与团队提供自托管记忆基础设施的平台**

Streamient 是一个开源记忆层：集中存储笔记、memories、URL 及其关系，通过内置 MCP 服务器（50 个工具，支持 stdio/SSE/Streamable HTTP 三种传输与 Bearer 认证）让 Claude Desktop、Cursor 等 MCP 客户端跨会话检索同一份上下文。包含全文与语义搜索（Typesense）、知识图谱链接、AI Chat、CLI（@streamient/cli）、浏览器扩展、Obsidian 双向同步与 Git 双向同步。提供云托管订阅版与功能相同的自托管开源版（AGPL-3.0），自托管基于 Docker Compose，依赖 Node.js 24+、MongoDB 6+、Memcached、Typesense。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，50 个工具覆盖笔记/memories/决策/URL/项目/图谱/搜索
- 三种传输方式（stdio、SSE、Streamable HTTP）与基于 token 的认证
- Obsidian 双向同步与 Git 双向同步
- CLI 将完整 MCP 工具目录暴露给 shell 脚本、CI 与编码 agent

## 适用场景

- 让团队在 Claude Desktop 与 Cursor 之间共享同一份项目记忆
- 自托管部署公司知识库并接入 MCP 客户端
- 把散落的笔记、URL 和决策整理成可被 AI 检索的上下文
- 在 CI 脚本或编码 agent 中通过 CLI 读写团队知识

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L12: Streamient is an open-source memory layer for AI-native teams and MCP-compatible tools. Store notes, memories, URLs
> L36: - **MCP Server** — 50 tools for notes, memories, decisions, URLs, projects, graph, and search
> L158: Streamient includes a built-in Model Context Protocol server with:

## 星数曲线

```mermaid
xychart-beta
    title "streamient/streamient 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-29 48 → 2026-12-28 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0218b679124b` · [字段定义](../../DATASET.md)*
