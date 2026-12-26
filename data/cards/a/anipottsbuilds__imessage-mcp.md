# anipottsbuilds/imessage-mcp

⭐ 37 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/anipottsbuilds/imessage-mcp) · [官网](https://npmjs.com/package/imessage-mcp) · 个人维护

**让 Claude/Cursor 等 MCP 客户端搜索和读取 iMessage 历史的本地服务器**

一个运行在 macOS 本地的只读 MCP 服务器，通过 chat.db 提供 iMessage/SMS/MMS/RCS 消息的搜索、会话读取、附件查看、变更同步与统计分析（消息量、回复时长）等 8 个工具。支持三级隐私模式（full/redacted/aggregate），需授予宿主应用完全磁盘访问权限；无账号、无云服务、无需编译，唯一网络请求为可选的 npm 版本检查。通过 npx 安装，或以 .mcpb 包装入 Claude Desktop。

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

- 8 个只读 MCP 工具：搜索、会话读取、附件查看、增量同步、通讯分析、联系人解析等
- 三级隐私模式（full/redacted/aggregate），附件去除位置与相机元数据
- 搜索索引在本机构建，SQLite checkpoint 可用时加密缓存
- 提供 catch_up/draft_reply/recall 等三个 prompt 与两个 Skills 工作流

## 适用场景

- 让 Claude Code 帮我回顾和总结最近的短信往来
- 在 Cursor/VS Code 中用自然语言查找某条消息
- 统计与某人的消息量和回复速度

## 场景标签

 · 领域:AI 生态/本地数据接入

## 证据(README 行号)

> L5: Search and read your Messages history from Claude, Codex, Cursor, VS Code, and any other MCP client.
> L9: Read-only. Runs on your Mac. No accounts, no cloud service, nothing to compile.
> L20: Standard config, for any client that reads `mcpServers` JSON:

## 星数曲线

```mermaid
xychart-beta
    title "anipottsbuilds/imessage-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-27 34 → 2026-12-26 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `af39a6fbc9ac` · [字段定义](../../DATASET.md)*
