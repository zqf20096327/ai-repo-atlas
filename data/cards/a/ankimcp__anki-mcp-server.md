# ankimcp/anki-mcp-server

⭐ 625 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ankimcp/anki-mcp-server) · [官网](https://ankimcp.ai) · 组织维护

**让 AI 助手通过 MCP 操作 Anki 记忆卡片的工具服务**

面向 Anki 间隔重复记忆卡应用的 MCP 服务器，暴露 53 个工具：复习与评分、牌组/笔记/标签/媒体/模板管理及统计查询，其中 11 个 GUI 工具可驱动 Anki 桌面界面完成笔记编辑流程。AI 助手借此可用自然语言抽卡、批量建卡、导入图片。运行依赖 Node.js 22.12.0+ 与 Anki 的 AnkiConnect 插件；支持 npm 全局安装/npx 运行、Claude Desktop 的 .mcpb 一键包与源码构建，通过 STDIO 或 HTTP 连接本地 MCP 客户端。同项目另有直接嵌入 Anki 的 addon 版本，适配 HTTP 与网页端客户端场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 暴露 53 个 MCP 工具，覆盖复习、牌组、笔记、标签、媒体与模板管理
- 11 个 GUI 工具驱动 Anki 桌面界面完成笔记编辑与创建
- 批量建卡（单次最多 100 条）与 RTL 等自定义模板创建
- 提供 .mcpb 一键安装包与 npm/npx 安装方式

## 适用场景

- 让 AI 助手陪我复习 Anki 卡片并讲解概念
- 用自然语言批量创建外语词汇卡
- 把本地图片导入到当前选中的笔记里
- 查询牌组的学习队列与复习统计

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L17: > - **STDIO transport** — Claude Desktop, Claude Code, Cursor, or any client that spawns the server as a subprocess
> L24: A Model Context Protocol (MCP) server that enables AI assistants to interact with Anki, the spaced repetition flash
> L48: The server exposes **53 MCP tools** — 42 essential tools for everyday Anki operations and 11 GUI tools that drive t

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 576 --> 629
    line [580, 582, 584, 586, 588, 590, 593, 597, 598, 601, 603, 606, 607, 608, 611, 614, 615, 618, 620, 621, 623, 625, 625]
```

2026-11-26 580 → 2026-12-25 625（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c0ee30aafff` · [字段定义](../../DATASET.md)*
