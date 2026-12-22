# bazylhorsey/mcp-server-obsidian

⭐ 23 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bazylhorsey/mcp-server-obsidian) · [官网](https://www.npmjs.com/package/mcp-server-obsidian) · 个人维护

**让 MCP 客户端直接读写 Obsidian 笔记库的 server**

为 Obsidian 笔记库提供 MCP 协议接入的 Node.js 服务器，直接读取 vault 文件夹，无需安装插件、不依赖 Obsidian 运行。向 MCP 客户端暴露笔记增删改查、全文搜索、知识图谱构建与分析、Canvas 读写、Dataview 风格 SQL 查询、模板渲染和周期笔记等约 40 个工具；支持本地与自托管远程 vault、多 vault 切换与只读模式。需 Node.js 22.13+，客户端经 npx 自动下载启动，可选装 Local REST API 插件以控制桌面端。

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

- 直接读取 vault 文件夹，无需插件、Obsidian 关闭也可用
- 知识图谱分析：关联笔记、hub/孤立笔记检测、路径查找
- Dataview 风格 SQL 查询与 frontmatter 元数据过滤
- 本地/远程多 vault 支持，每库可设只读

## 适用场景

- 让 Claude Desktop 等客户端检索、搜索和整理我的 Obsidian 笔记
- 分析笔记之间的链接关系并发现可补充的双链
- 用自然语言基于模板创建日记和周期笔记
- 对 vault 中的笔记做类 Dataview 的元数据查询

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: A Model Context Protocol (MCP) server for Obsidian vaults: notes, search, knowledge graph analysis, canvas, Dataview
> L120: Requires Node.js 22.13 or newer. There is nothing to install by hand: an MCP client starts the server with `npx`, 
> L274: The server exposes the following tools through the MCP protocol. Every tool takes a `vault` argument; it may be om

## 星数曲线

```mermaid
xychart-beta
    title "bazylhorsey/mcp-server-obsidian 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-22"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-06 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `92de6797d0eb` · [字段定义](../../DATASET.md)*
