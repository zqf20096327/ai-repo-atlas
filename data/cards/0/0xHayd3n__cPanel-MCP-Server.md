# 0xHayd3n/cPanel-MCP-Server

⭐ 33 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/0xHayd3n/cPanel-MCP-Server) · 个人维护

**让 AI 助手通过自然语言管理 cPanel 主机的 MCP 服务器**

实现 Model Context Protocol 的服务器，直连 cPanel 的 UAPI 与 API2，向 Claude Code、Cursor 等 MCP 客户端注册 164 个工具，覆盖文件、MySQL/PostgreSQL、邮件（DKIM/SPF）、DNS/DNSSEC、域名、SSL、PHP、cron、安全（WAF/IP 封锁/2FA）、备份、FTP、Git 部署与 Passenger 应用等主机管理操作。凭据通过环境变量在运行时加载，默认强制 HTTPS，仅回环地址可显式放行 HTTP。需 Node.js 18+ 与具备 API token 权限的 cPanel 账户。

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

- 164 个工具覆盖 DNS、邮件、数据库、SSL、安全、备份等 cPanel 管理操作
- 直连 cPanel UAPI 与 API2，共享带重试与错误处理的认证客户端
- 提供 Claude Code 插件市场安装、npx 运行与源码构建三种方式
- 默认强制 HTTPS，凭据仅从环境变量读取

## 适用场景

- 通过对话让 AI 助手管理托管账户的 DNS 记录与 SSL 证书
- 批量配置邮件账户、转发规则与 DKIM/SPF
- 在 AI 客户端中执行备份、恢复与安全策略调整

## 场景标签

 · 领域:主机管理/DevOps 工具

## 证据(README 行号)

> L7: A comprehensive Model Context Protocol (MCP) server for managing cPanel hosting accounts through AI assistants. Conn
> L156: Then configure your MCP client (`claude_desktop_config.json`, `cline_mcp_settings.json`, Cursor, or VS Code):

## 星数曲线

```mermaid
xychart-beta
    title "0xHayd3n/cPanel-MCP-Server 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 26 --> 34
    line [27, 28, 29, 31, 32, 33, 33]
```

2026-12-04 27 → 2027-01-02 33（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `73491dbd2682` · [字段定义](../../DATASET.md)*
