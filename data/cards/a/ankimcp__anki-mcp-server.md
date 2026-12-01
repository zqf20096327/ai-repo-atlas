# ankimcp/anki-mcp-server

⭐ 584 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ankimcp/anki-mcp-server) · [官网](https://ankimcp.ai) · 个人维护

**让 AI 助手通过 MCP 协议操作 Anki 记忆卡片的中间层服务**

一个 Model Context Protocol 服务器，向 AI 助手暴露 53 个工具（42 个基础工具加 11 个 GUI 工具），覆盖 Anki 的复习调度、牌组管理、笔记增删改、标签、媒体文件、模板与统计等操作。需要本机运行 Anki 并安装 AnkiConnect 插件，Node.js 22.12 以上。提供 npm 全局安装、npx 运行、Claude Desktop 的 .mcpb 一步安装包和源码构建四种方式；支持 STDIO 与 HTTP 两种传输，同项目另有直接运行在 Anki 内的 addon 形态。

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

- 53 个 MCP 工具覆盖复习、牌组、笔记、标签、媒体、模板与统计
- 11 个 GUI 工具可驱动 Anki 桌面界面完成笔记编辑流程
- 支持 STDIO 与 HTTP 传输，另提供 .mcpb 一步安装包
- 同一 ankimcp.ai 项目下另有免 Node.js 的 AnkiMCP addon 形态

## 适用场景

- 让 Claude Desktop 通过对话辅助复习记忆卡片并逐卡评分
- 用自然语言批量创建带 RTL 样式的词汇笔记
- 把本地图片或 URL 图片导入 Anki 笔记字段
- 查询牌组学习统计与复习历史模式

## 场景标签

 · 领域:教育/学习工具与 AI 接入层

## 证据(README 行号)

> L13: > The addon (GitHub) runs the MCP server directly inside Anki. There is no Node.js to install, no AnkiConnect to co
> L17: > - **STDIO transport** — Claude Desktop, Claude Code, Cursor, or any client that spawns the server as a subprocess
> L139: - Anki with AnkiConnect plugin installed
> L140: - Node.js 22.12.0+

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server 星数(近 23 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 526 --> 589
    line [537, 538, 539, 540, 541, 531, 549, 551, 553, 556, 557, 558, 559, 563, 567, 570, 571, 573, 577, 580, 582, 584, 584]
```

2026-10-29 537 → 2026-12-01 584（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d5873047b75d` · [字段定义](../../DATASET.md)*
