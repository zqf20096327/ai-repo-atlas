# nikolausm/imap-mcp-server

⭐ 164 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nikolausm/imap-mcp-server) · 个人维护

**让 AI 助手通过 MCP 搜索、收发和整理 IMAP 邮箱的服务器**

一个实现 Model Context Protocol 的 TypeScript 服务器，向 AI 客户端暴露邮件工具：搜索、读取、移动、标记、批量删除邮件，通过 SMTP 发送/回复/转发，以及文件夹管理和多账户支持。凭据以 AES-256 加密存储在本地 accounts.json，可用环境变量在运行时注入而不落盘；提供 Web 安装向导（默认仅监听 loopback）、15+ 邮箱服务商预设和自动 SMTP 配置。支持只读模式与工具白名单限制，可选 CSV 移动审计日志。需 Node.js 22.12+。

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

- AES-256 加密的凭据存储，支持环境变量注入且在启动后从 process.env 清除
- 只读模式与工具 allowlist 两种权限收窄方式
- Web 设置向导仅监听 127.0.0.1，远程使用需 SSH 隧道或 token
- 邮件移动的 CSV 审计日志，只写信封头不写正文与凭据

## 适用场景

- 让 Claude Desktop 或 Claude Code 帮我搜索和清理多个邮箱
- 通过对话让助手回复、转发邮件并整理文件夹
- 给助手只配只读权限来安全地查阅收件箱

## 场景标签

 · 领域:AI 生态/邮箱集成

## 证据(README 行号)

> L5: A powerful Model Context Protocol (MCP) server that provides seamless IMAP email integration with secure account man
> L34: This is the easiest way to use the server in an MCP client (see Configuration for ready-to-paste `npx` configs).
> L295: By default all tools are exposed. You can restrict which tools the agent sees

## 星数曲线

```mermaid
xychart-beta
    title "nikolausm/imap-mcp-server 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 139 --> 166
    line [141, 142, 143, 145, 147, 148, 149, 150, 153, 157, 159, 161, 162, 163, 164, 164]
```

2026-11-30 141 → 2026-12-29 164（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2be3b0302f73` · [字段定义](../../DATASET.md)*
