# kahflane/whatsapp-mcp

⭐ 12 · TypeScript · MIT · 推送 2026-05-31 · [GitHub](https://github.com/kahflane/whatsapp-mcp) · 个人维护

**给 AI agent 接入 WhatsApp 的 MCP 服务器（87 个工具）**

基于 Model Context Protocol 的 WhatsApp 接入服务器，单进程同时承担 MCP 服务器与 WhatsApp 客户端，通过 Baileys 库以 WebSocket 链接账号，消息与凭证存于本地 SQLite。提供 87 个工具覆盖收发消息、群组管理、状态发布、定时发送、模板与关键词自动回复，并内置防封发送节流、每日上限与全局发送开关。通过 npx/bunx 按需运行或源码运行，适配任意 MCP 客户端。README 明确警告该自动化违反 WhatsApp 服务条款、账号存在被封风险，建议使用专用号码。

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

- 87 个 MCP 工具：收发、搜索、群组、状态、定时、模板、自动回复
- 本地 SQLite 存储消息历史，读取与全文搜索可离线
- 防封机制：抖动发送间隔、每日上限（默认 100）、一键 kill-switch
- npx/bunx 按需运行，无需安装步骤；也支持 git clone 源码运行

## 适用场景

- 让 Claude Code/Cursor 等 agent 代为读取和发送 WhatsApp 消息
- 为群聊做离线全文检索与摘要
- 定时发送消息与关键词自动回复
- 管理群组成员、邀请链接与加入请求

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Read, search, send, schedule, and manage WhatsApp — all through the Model Context Protocol. 87 tools, one process (N
> L7: Works with **any MCP client** — Claude Code, Claude Desktop, Cursor, Windsurf, VS Code (Copilot), OpenAI Codex CLI, 
> L125: One process is *both* the MCP server and the WhatsApp client — a single long-lived WebSocket shared by every tool,

## 星数曲线

```mermaid
xychart-beta
    title "kahflane/whatsapp-mcp 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-26", "2026-12-28"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-19 10 → 2026-12-28 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e58de5500aac` · [字段定义](../../DATASET.md)*
