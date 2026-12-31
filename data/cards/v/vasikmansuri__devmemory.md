# vasikmansuri/devmemory

⭐ 15 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/vasikmansuri/devmemory) · [官网](https://www.npmjs.com/package/@vasikmansuri/devmemory) · 个人维护

**给 AI 编码 agent 提供本地持久化项目记忆的 MCP 服务器与 CLI**

以 MCP 服务器（stdio，9 个工具）和 15 条命令 CLI 的形式，为 Claude Code、Cursor 等 MCP 客户端提供跨会话的项目记忆：记录决策、架构、调试教训与约定，用 SQLite FTS5 做关键词检索并按重要性/置信度/时间加权排序，每条记忆带来源与生命周期管理。数据全部存于本机单个 SQLite 文件，写入前做密钥脱敏，项目间相互隔离。要求 Node.js ≥ 22.12；目前仅关键词检索，不支持语义检索，Cursor 集成未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具与 15 条 CLI 命令，支持 JSON 输出与明确退出码
- SQLite FTS5 关键词检索，BM25 排序并按重要性、置信度、时间加权
- 存储前密钥脱敏，检索结果按不可信数据处理以防提示注入
- 项目级记忆隔离，支持去重、冲突提示、可逆归档与导入导出

## 适用场景

- 让 Claude Code 跨会话记住项目架构与技术决策
- 团队通过 .mcp.json 共享同一套项目记忆配置
- 用 CLI 在自动化脚本中写入和检索项目知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### Persistent, local-first memory for AI coding agents. An MCP server and CLI for Claude Code, Cursor and other MCP
> L22: **DevMemory gives your AI agent long-term project memory** through the Model Context Protocol (MCP):
> L34: - 🔌 **MCP server.** 9 tools over stdio, verified with **Claude Code**. Works with any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "vasikmansuri/devmemory 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0f82407c3df1` · [字段定义](../../DATASET.md)*
