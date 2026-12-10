# anipottsbuilds/imessage-mcp

⭐ 35 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/anipottsbuilds/imessage-mcp) · [官网](https://npmjs.com/package/imessage-mcp) · 个人维护

**让 Claude/Cursor 等 MCP 客户端搜索和读取 iMessage 历史的本地服务器**

一个运行在 macOS 上的只读 MCP 服务器，通过标准 mcpServers 配置接入 Claude、Codex、Cursor、VS Code 等客户端，使其能以自然语言检索和阅读 iMessage/SMS/MMS/RCS 消息历史。提供搜索、会话读取、附件查看（去除位置信息）、增量同步、通讯分析与联系人解析等 8 个工具，以及三个 prompt 与两个 Skill。支持隐私分级（full/redacted/aggregate）、加密缓存与 HTTP 传输；所有工具标记 readOnlyHint，不发送消息。需 macOS 14+、Node.js 24.16+（npx 安装）并为客户端授予完全磁盘访问权限。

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

- 8 个只读工具：消息搜索、会话读取、增量同步、通讯统计、联系人解析等
- 三级隐私模式（full/redacted/aggregate）限制客户端可见内容
- 搜索索引本机构建并以密钥派生方式加密缓存，无账户、无遥测
- 支持 stdio 与本机 HTTP 传输（需 API token）

## 适用场景

- 让 AI 助手用自然语言帮我追上没读完的短信
- 在 Cursor/VS Code 里搜索某条消息或整个会话记录
- 统计联系人回复速度、消息量和本周对话概况

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Read-only. Runs on your Mac. No accounts, no cloud service, nothing to compile.
> L20: Standard config, for any client that reads `mcpServers` JSON:
> L158: Every tool is read-only and marked `readOnlyHint`. Results use plain ids (`message_id`, `chat_id`, `attachment_id`

## 星数曲线

```mermaid
xychart-beta
    title "anipottsbuilds/imessage-mcp 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-22", "2026-12-05", "2026-12-10"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-11 31 → 2026-12-10 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fbaa6b11d1b1` · [字段定义](../../DATASET.md)*
