# smith-and-web/obsidian-mcp-server

⭐ 20 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/smith-and-web/obsidian-mcp-server) · [官网](https://github.com/smith-and-web/obsidian-mcp-server#readme) · 组织维护

**让 AI 助手读写、检索与管理 Obsidian 笔记库的 MCP 服务器**

以 HTTP+SSE 方式提供 MCP 协议服务的服务器：将 Obsidian vault 暴露为工具集，覆盖笔记 CRUD、批量读取、按标题的段落操作、frontmatter/标签管理、全文检索、反链与坏链检测、正则批量替换与目录管理。可选语义检索基于 Postgres+pgvector 与本地 Ollama 嵌入，数据不出本地网络。写入侧提供 sha 条件写、变更日志与撤销、agent 写入限速与开关。需 Node.js 20.19+，仅支持 SSE，不支持 stdio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 个 MCP 工具：笔记 CRUD、段落操作、标签/ frontmatter、全文检索与链接检测
- 可选语义检索：混合向量+全文，本地嵌入，仅在设置 DATABASE_URL 时启用
- 写入安全机制：expectedSha 条件写、变更日志与 undo、agent 写入日上限与冻结文件
- 仅 HTTP+SSE 传输，支持 API_KEY 认证与 mcp-remote 桥接 stdio 客户端

## 适用场景

- 通过 Claude Desktop 或 Cursor 用自然语言整理和检索笔记库
- 让 AI 助手批量打标签、审计缺失标签、修复坏链
- 在本地网络内部署带语义搜索的私有知识库访问服务

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L12: A Model Context Protocol (MCP) server that enables AI assistants like Claude to interact with your Obsidian vault. 
> L53: **How clients connect:** the server speaks MCP over **HTTP + SSE only** (there is no stdio mode). You start it (npx

## 星数曲线

```mermaid
xychart-beta
    title "smith-and-web/obsidian-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1509f2a1a3ed` · [字段定义](../../DATASET.md)*
