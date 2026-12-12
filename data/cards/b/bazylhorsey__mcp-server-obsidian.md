# bazylhorsey/mcp-server-obsidian

⭐ 23 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bazylhorsey/mcp-server-obsidian) · [官网](https://www.npmjs.com/package/mcp-server-obsidian) · 个人维护

**让 MCP 客户端读写与检索 Obsidian 笔记库的服务器**

面向 Obsidian 用户的 MCP 服务器：直接读取 vault 文件夹，无需插件，Obsidian 是否运行均可工作。提供笔记增删改查、全文与标签搜索、知识图谱构建与分析（相关笔记、链接建议、路径查找）、Canvas 文件操作、SQL 式 Dataview 查询、模板系统与周期笔记。支持本地与自托管远程 vault，可配置只读模式；可选接入 Local REST API 插件以控制 Obsidian 桌面应用。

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

- 直接读取 vault 文件夹，无需插件，本地改动自动同步
- 知识图谱分析：相关笔记、链接建议、孤立笔记与聚类
- SQL 式 Dataview 查询与模板/周期笔记工具
- 多 vault 支持，每个 vault 可设只读

## 适用场景

- 让 Claude Desktop 等 MCP 客户端检索和整理我的 Obsidian 笔记
- 基于笔记间链接生成知识图谱并发现潜在关联
- 用模板和周期笔记自动创建日记、周记等笔记

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L6: A Model Context Protocol (MCP) server for Obsidian vaults: notes, search, knowledge graph analysis, canvas, Dataview
> L118: Requires Node.js 22.13 or newer. There is nothing to install by hand: an MCP client starts the server with `npx`, 
> L130: claude mcp add obsidian -e OBSIDIAN_VAULT_PATH=/path/to/your/vault -- npx -y mcp-server-obsidian

## 星数曲线

```mermaid
xychart-beta
    title "bazylhorsey/mcp-server-obsidian 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-12"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-06 23 → 2026-12-12 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6870fed17d43` · [字段定义](../../DATASET.md)*
