# matthewdonsemail-lab/log

⭐ 103 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/matthewdonsemail-lab/log) · [官网](https://log.listeningkit.com) · 组织维护

**CLI+MCP 服务器：让 AI agent 以你的口吻管理六大社交平台私信与回复**

log 是一个本地运行的命令行工具与 MCP 服务器，接入 X、Discord、Slack、Instagram、Reddit、LinkedIn、TikTok 等平台的私信、群聊、回复与通知，为 Claude Code、Codex、Cursor 等 agent 提供工具；草稿经本地 voice gate 按用户历史回复打分，默认 dry run，需 --live 才发送；每账号有每日读写配额与静默时段，收到的消息经本地模型检查注入攻击，登录凭据不暴露给 agent，数据存于本机 ~/.logCli。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 log 命令与 logMcp MCP 服务器，支持 Claude Code/Codex/Cursor 等多种 harness 接入
- 草稿按用户真实写作风格打分的 voice gate，默认 dry run 需 --live 才发送
- 本地小模型检测 AI 代写、消息注入与 token stealer，收发双向检查
- 每账号每日读写限额、静默时段，全部操作记录到本地 SQLite 数据库

## 适用场景

- 让 AI agent 读取并代拟各社交平台私信与回复，人工批准后发送
- 在终端统一查看 X、Discord、Slack 等多个收件箱
- TikTok 视频与话题标签搜索并导出详情

## 场景标签

 · 领域:社交媒介自动化/agent 工具

## 证据(README 行号)

> L13:  MCP server: logMcp
> L79: log lets you, or your AI agent, read and reply to your own social accounts. It reads DMs, group chats, replies and 
> L105: |Codex, Cursor, OpenCode and other MCP clients|add `logMcp` as a stdio MCP server: docs/mcp.md|

## 星数曲线

```mermaid
xychart-beta
    title "matthewdonsemail-lab/log 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03"]
    y-axis "stars" 31 --> 109
    line [37, 49, 59, 61, 63, 67, 69, 70, 88, 92, 94, 96, 99, 102, 103, 103]
```

2026-11-10 37 → 2026-12-03 103（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `9003a0904868` · [字段定义](../../DATASET.md)*
