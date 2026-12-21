# sudiptacmd/kaleidb

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/sudiptacmd/kaleidb) · [官网](https://sudiptacmd.github.io/kaleidb/) · 个人维护

**给开发者的桌面数据库查看器，内置 MCP 供 AI agent 访问**

基于 Rust 核心、Tauri 2 与 Svelte 5 的开源桌面应用，在一个原生窗口中浏览和编辑 SQL、文档、键值与向量数据库；驱动内置，粘贴连接 URL 即可填表。功能包括 schema 树、虚拟化表格、CodeMirror 查询编辑器、可视化查询构建、ER 图、图表与仪表盘、MongoDB 文档树、Redis 键浏览和带相似度搜索的 2D 向量图。内置 kaleidb-mcp stdio 服务器，AI agent 可按连接设置 off/read/approve/write 四级访问权限复用已存连接。当前为 0.1.0 预发布，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 kaleidb-mcp stdio MCP 服务器，按连接设置 off/read/approve/write 四级 AI 访问权限
- 支持 PostgreSQL、MySQL、MariaDB、SQLite、MongoDB、Redis/Valkey、Qdrant、Chroma 八类数据库
- Ask AI 功能支持自然语言转 SQL，可用 Anthropic/OpenAI/Gemini 的 key 或本地 Ollama 模型
- Rust 核心 + 系统自带 webview，虚拟化表格处理 10 万+ 行

## 适用场景

- 在统一客户端里管理 SQL、NoSQL 与向量数据库连接
- 让 Claude Code 等 agent 在授权范围内查询或修改数据库
- 生产库只读保护下安全地浏览与编辑数据
- 对向量集合做 2D 可视化与相似度搜索

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: Kaleidb is a free, open-source desktop app for browsing and editing your databases. It opens SQL, document, key-val
> L28: - **AI agents:** a built-in MCP server (`kaleidb-mcp`) for Claude Code, Claude Desktop, Cursor and opencode, with a

## 星数曲线

```mermaid
xychart-beta
    title "sudiptacmd/kaleidb 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-13 3 → 2026-12-21 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `15289b682df8` · [字段定义](../../DATASET.md)*
