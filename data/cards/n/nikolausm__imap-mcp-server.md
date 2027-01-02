# nikolausm/imap-mcp-server

⭐ 165 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nikolausm/imap-mcp-server) · 个人维护

**MCP 服务器：让 AI 助手搜索、读取、发送和管理多邮箱邮件**

基于 TypeScript 的 Model Context Protocol 服务器，向 MCP 客户端暴露 IMAP/SMTP 邮件工具：搜索、读取、移动、标记、批量删除邮件，经 SMTP 发送/回复/转发，文件夹管理，支持多账户与连接池。凭证以 AES-256 加密存储，提供 Web 设置向导（仅监听回环，远程可用 SSH 隧道或 token），支持环境变量运行时注入凭证。可配置只读模式或工具白名单，邮件移动可记录审计 CSV。要求 Node.js 22.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索/读取/发送/移动/批量删除等邮件操作工具集
- AES-256 加密凭证存储与环境变量运行时注入
- 15+ 邮箱服务商预配置的 Web 设置向导
- 只读模式与工具白名单限制 agent 可见工具

## 适用场景

- 在 Claude Code/Claude Desktop 中让助手代管邮箱收发与整理
- 以只读模式让助手检索邮件而无法发送或删除
- 在服务器/NAS 上通过 SSH 隧道远程配置邮箱账户

## 场景标签

 · 领域:AI 生态工具/邮件集成

## 证据(README 行号)

> L5: A powerful Model Context Protocol (MCP) server that provides seamless IMAP email integration with secure account man
> L34: This is the easiest way to use the server in an MCP client (see Configuration for ready-to-paste `npx` configs).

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `39fde543b8ea` · [字段定义](../../DATASET.md)*
