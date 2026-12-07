# shaqmughal/seekstone

⭐ 41 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/shaqmughal/seekstone) · [官网](https://seekstone.dev) · 个人维护

**面向 MCP 客户端的 Obsidian 库直读检索服务器**

以文件系统直连方式为 Claude 等 MCP 客户端提供 Obsidian 库的读写与检索：不依赖 Obsidian 应用运行或 REST 插件，进程内维护全文索引，支持模糊全文检索、可选的本地语义检索（一次性约 30 MB 嵌入模型下载，运行时离线）以及按 frontmatter 属性/标签/时间的结构化查询。返回约 2 KB 的排名摘录以控制上下文占用，共 26 个工具，支持 SEEKSTONE_READ_ONLY 只读模式。MIT 许可，Node.js ≥ 22.22，支持 macOS/Linux/Windows。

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

- 文件系统直连，Obsidian 应用关闭时仍可工作
- 三种检索模式：全文、可选本地语义、frontmatter 结构化查询
- 搜索结果以排名摘录返回，单次查询约 2 KB
- 提供 seekstone init 非交互式配置 Claude Desktop/Claude Code/Cursor/VS Code

## 适用场景

- 让 Claude 搜索和读取我的整个 Obsidian 笔记库
- 用自然语言查询如'本周改动了哪些草稿笔记'
- 在笔记数量增长后仍保持低延迟检索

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-07"]
    y-axis "stars" 33 --> 42
    line [34, 35, 36, 38, 40, 41, 41]
```

2026-11-07 34 → 2026-12-07 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a1d8fb88e38f` · [字段定义](../../DATASET.md)*
