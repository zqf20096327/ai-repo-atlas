# shaqmughal/seekstone

⭐ 42 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shaqmughal/seekstone) · [官网](https://seekstone.dev) · 个人维护

**免插件直读 Obsidian 库的 MCP 服务器，控制返回上下文体积**

Seekstone 是一个 Obsidian MCP 服务器，让 Claude 等 Model Context Protocol 客户端直接读写磁盘上的 Obsidian vault，无需运行 Obsidian 应用或安装 Local REST API 插件。它维护进程内全文索引，提供关键词全文检索（模糊与前缀匹配）、可选的本地语义检索（设备端嵌入模型，一次性下载约 30 MB）和按 frontmatter 属性/标签/时间/大小的结构化查询 query_notes。搜索默认返回约 120 字符的排序摘录，payload 约 2 KB；共 26 个工具，支持只读模式（去掉 11 个写工具）。通过 npm 分发，支持 Claude Desktop、Claude Code、Cursor、VS Code 等客户端，跨 macOS/Linux/Windows。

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

- 进程内暖索引，关键词搜索毫秒级返回，无需 Obsidian 应用或插件运行
- 搜索返回排序摘录，payload 约 2 KB，含语义搜索与 frontmatter 结构化查询
- 26 个 MCP 工具，SEEKSTONE_READ_ONLY=1 可切只读模式降低工具列表 token 开销
- npx -y seekstone init 非交互式自动检测 vault 并写入客户端配置

## 适用场景

- 让 Claude 直接检索和读取我的 Obsidian 笔记库
- 用结构化查询回答『这周改了哪些草稿笔记』
- 在 Claude Desktop 里一键安装并选择 vault

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L43: **Seekstone is an Obsidian MCP server** — it gives Claude (and any Model Context Protocol client) direct read and w
> L54: Published on npm as `seekstone` — install with `npx -y seekstone`. (Previously also published as `obsidian-mcp-seek
> L110: `seekstone init` is fully non-interactive — with `--write` it validates the vault and patches the client config in

## 星数曲线

```mermaid
xychart-beta
    title "shaqmughal/seekstone 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-04 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `593df4ac12bf` · [字段定义](../../DATASET.md)*
