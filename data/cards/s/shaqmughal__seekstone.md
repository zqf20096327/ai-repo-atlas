# shaqmughal/seekstone

⭐ 41 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/shaqmughal/seekstone) · [官网](https://seekstone.dev) · 个人维护

**让 Claude/Cursor 等 MCP 客户端直读 Obsidian 库的本地服务器**

Seekstone 是一个 Obsidian vault 的 MCP 服务器，为 Claude 等 Model Context Protocol 客户端提供对笔记库的直接读写。区别于经 Obsidian Local REST API 插件的方案，它直接从磁盘读取并维护进程内全文索引，无需运行 Obsidian 应用或安装插件；搜索返回约 2 KB 的排序摘录而非全文，以控制上下文窗口占用。提供全文搜索、可选的本地语义搜索（一次性下载约 30 MB 嵌入模型）、frontmatter 结构化查询共 26 个工具，数据不离开本机。发布于 npm，支持 Claude Desktop/Cursor/VS Code 等客户端的一键或引导安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件系统直读，无需插件与运行中的 Obsidian 应用
- 三种搜索模式：全文（模糊/前缀）、可选本地语义、frontmatter 结构化查询 query_notes
- 搜索返回约 2 KB 摘录，关键词搜索毫秒级返回
- SEEKSTONE_READ_ONLY=1 剔除 11 个写工具以降低工具列表 token 占用

## 适用场景

- 在 Claude Desktop 中搜索和读取我的 Obsidian 笔记库
- 用自然语言查询'本周修改过哪些草稿笔记'等 frontmatter 条件
- 在 Cursor/VS Code 的 agent 中接入本地笔记检索
- 大笔记库下避免搜索结果撑爆模型上下文窗口

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L43: **Seekstone is an Obsidian MCP server** — it gives Claude (and any Model Context Protocol client) direct read and w
> L54: Published on npm as `seekstone` — install with `npx -y seekstone`. (Previously also published as `obsidian-mcp-seek
> L96: When a session starts, most MCP clients load the server's tool list (each tool's name, description, and input schem

## 星数曲线

```mermaid
xychart-beta
    title "shaqmughal/seekstone 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05"]
    y-axis "stars" 33 --> 42
    line [34, 35, 36, 38, 40, 41, 41]
```

2026-11-02 34 → 2026-12-05 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `71defa1bbb28` · [字段定义](../../DATASET.md)*
