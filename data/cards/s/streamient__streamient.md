# streamient/streamient

⭐ 49 · JavaScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/streamient/streamient) · [官网](https://streamient.com) · 组织维护

**面向 AI 团队的自托管记忆层：沉淀知识供 MCP 客户端复用**

开源记忆基础设施，将笔记、记忆条目、URL 与关系图存储在统一知识库中，通过内置 MCP Server（46 个工具，支持 stdio/SSE/Streamable HTTP 三种传输）供 Claude Desktop、Cursor 等 MCP 客户端跨会话检索上下文。提供全文本与语义搜索（Typesense）、基于标签与语义的知识图谱、AI 聊天、CLI、浏览器扩展与 Obsidian 双向同步。可使用云端订阅版，或以 Docker Compose 自托管；自托管版要求 Node.js >= 24、MongoDB 6+、Memcached 与 Typesense。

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

- 内置 MCP Server 提供 46 个工具，支持 stdio、SSE、Streamable HTTP 三种传输
- 笔记、记忆、URL 与知识图谱统一存储，支持全文本与语义搜索
- 提供 CLI、浏览器扩展与 Obsidian 双向同步、Git 双向同步
- 支持 Docker Compose 自托管，云端与自托管功能一致

## 适用场景

- 让团队多个 AI 工具共享同一份持久化上下文记忆
- 将散落的项目决策、偏好与文档沉淀为可检索的知识库
- 自托管管理公司知识并接入 MCP 兼容客户端
- 通过 Obsidian 或浏览器扩展就近采集笔记与网页

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L12: Streamient is an open-source memory layer for AI-native teams and MCP-compatible tools. Store notes, memories, URLs
> L36: - **MCP Server** — 46 tools for notes, memories, URLs, projects, graph, and search
> L158: Streamient includes a built-in Model Context Protocol server with:

## 星数曲线

```mermaid
xychart-beta
    title "streamient/streamient 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-26", "2026-12-27"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-28 48 → 2026-12-27 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b57043f1ff55` · [字段定义](../../DATASET.md)*
