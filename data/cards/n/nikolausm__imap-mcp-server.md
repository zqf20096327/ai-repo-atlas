# nikolausm/imap-mcp-server

⭐ 165 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nikolausm/imap-mcp-server) · 个人维护

**让 AI 助手通过 MCP 搜索、读取、发送和整理多个 IMAP 邮箱**

一个提供 IMAP/SMTP 邮件操作的 Model Context Protocol 服务器，供 Claude Code、Claude Desktop、Cursor 等 MCP 客户端调用。支持邮件搜索、读取、移动、标记、删除与批量删除，经 SMTP 发送、回复与转发，文件夹管理与未读统计，可同时管理多个账户。凭据以 AES-256 加密存储于 ~/.imap-mcp/accounts.json，带 Web 设置向导（仅监听 loopback）、15+ 邮箱服务商预设、环境变量注入凭据、只读模式与工具白名单、移动邮件 CSV 审计日志。运行需 Node.js 22.12+。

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

- IMAP 搜索/读取/移动/删除与 SMTP 发送/回复/转发等邮件操作工具
- AES-256 加密凭据存储，支持密码管理器环境变量注入且不写回配置
- Web 设置向导含 15+ 邮箱服务商预设与自动 SMTP 配置
- 只读模式（IMAP_MCP_READ_ONLY）与工具白名单（IMAP_MCP_ENABLED_TOOLS）

## 适用场景

- 让 Claude Desktop 直接读取和搜索我的多个邮箱
- 通过对话让助手代为回复、转发和归档邮件
- 以只读模式给助手权限，让它清理或分析垃圾邮件

## 场景标签

 · 领域:AI 助手工具/MCP 邮件集成

## 证据(README 行号)

> L5: A powerful Model Context Protocol (MCP) server that provides seamless IMAP email integration with secure account man
> L224: ### Claude Code (CLI)

## 星数曲线

```mermaid
xychart-beta
    title "nikolausm/imap-mcp-server 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 140 --> 167
    line [142, 143, 145, 147, 148, 149, 150, 153, 157, 159, 161, 162, 163, 164, 165, 165]
```

2026-12-04 142 → 2027-01-02 165（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3626a7384745` · [字段定义](../../DATASET.md)*
