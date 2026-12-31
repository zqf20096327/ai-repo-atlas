# anipottsbuilds/imessage-mcp

⭐ 38 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/anipottsbuilds/imessage-mcp) · [官网](https://npmjs.com/package/imessage-mcp) · 个人维护

**让 MCP 客户端搜索读取 Mac iMessage 历史的只读服务器**

一个运行在本机 macOS 上的 MCP 服务器，通过只读方式打开 Messages 数据库，向 Claude、Codex、Cursor、VS Code 等 MCP 客户端暴露消息搜索、会话读取、附件查看、变更同步、通讯统计等 8 个工具。支持 iMessage/SMS/MMS/RCS，保留编辑、撤回、回应与已读回执；提供三级隐私模式、加密搜索缓存与 HTTP 传输选项。安装要求 macOS 14+ 与 Node.js 24，需为目标客户端授予完全磁盘访问权限。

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

- 8 个只读 MCP 工具：搜索、会话读取、附件、同步、通讯分析、联系人解析等
- 支持 iMessage/SMS/MMS/RCS 及编辑、撤回、回应、已读回执
- 三级隐私模式（full/redacted/aggregate）与本地加密搜索缓存
- 提供 catch_up/draft_reply/recall 三个预设 prompt 与两个 Skills 工作流

## 适用场景

- 让 AI 客户端帮我回顾和检索 iMessage 聊天记录
- 统计某人的回复速度和聊天活跃度
- 以脱敏模式把消息内容交给客户端，限制可见范围

## 场景标签

 · 领域:消息数据接入/MCP 工具

## 证据(README 行号)

> L5: Search and read your Messages history from Claude, Codex, Cursor, VS Code, and any other MCP client.
> L9: Read-only. Runs on your Mac. No accounts, no cloud service, nothing to compile.
> L20: Standard config, for any client that reads `mcpServers` JSON:

## 星数曲线

```mermaid
xychart-beta
    title "anipottsbuilds/imessage-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-12-02 34 → 2026-12-31 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `49cbf92d02b8` · [字段定义](../../DATASET.md)*
