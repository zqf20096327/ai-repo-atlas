# ankimcp/anki-mcp-server

⭐ 582 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ankimcp/anki-mcp-server) · [官网](https://ankimcp.ai) · 组织维护

**让 AI 助手通过 MCP 操作 Anki 记忆卡片的中间层服务器**

提供 53 个 MCP 工具（42 个基础工具 + 11 个 GUI 工具），覆盖复习、牌组/笔记/标签/媒体/模板管理与统计，使接入的 AI 助手能以自然语言驱动 Anki。支持 STDIO 与 HTTP 两种传输，npm、MCPB 包与源码三种安装方式；另推荐同项目的 AnkiMCP 插件（在 Anki 内直接运行）。运行需 Anki 安装 AnkiConnect 插件与 Node.js 22.12.0+。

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

- 暴露 53 个 MCP 工具覆盖 Anki 复习与牌组/笔记/模板/媒体管理
- 支持 STDIO（Claude Desktop 等桌面客户端）与 HTTP 传输
- 提供 MCPB 一键安装包与 npm 全局/npx 运行方式
- 含 11 个驱动 Anki 桌面界面的 GUI 工具

## 适用场景

- 用 AI 助手陪练复习牌组并记录评分
- 对话式批量创建/编辑 Anki 笔记与模板
- 查询牌组统计与复习历史数据

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L24: A Model Context Protocol (MCP) server that enables AI assistants to interact with Anki, the spaced repetition flash
> L48: The server exposes **53 MCP tools** — 42 essential tools for everyday Anki operations and 11 GUI tools that drive t

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 526 --> 587
    line [535, 536, 537, 538, 539, 540, 541, 531, 549, 551, 553, 556, 557, 558, 559, 563, 567, 570, 571, 573, 577, 580, 582, 582]
```

2026-10-27 535 → 2026-11-29 582（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3ebb370d257a` · [字段定义](../../DATASET.md)*
