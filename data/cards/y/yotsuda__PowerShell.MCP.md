# yotsuda/PowerShell.MCP

⭐ 123 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yotsuda/PowerShell.MCP) · [官网](https://www.powershellgallery.com/packages/PowerShell.MCP) · 个人维护

**让 Claude Code 等 MCP 客户端在可见控制台中运行 PowerShell 与 CLI 工具**

一个面向 MCP 客户端的 PowerShell 服务器模块：AI 在用户桌面打开的 PowerShell 控制台中执行命令与 CLI 工具，用户可实时查看每条命令、代为输入密码/MFA/sudo 等敏感凭据、随时关闭窗口终止命令而不中断会话，并可随时授予或收回管理员权限。支持多并行控制台、最多四台远程机器、会话转录审计；凭命名管道本地运行，仅远程控制时开放 TCP 端口。通过 PowerShell Gallery 安装，提供 Add-PwshMcp 一条命令接入 Claude Code/Claude Desktop/OpenCode。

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

- AI 与用户共享同一控制台，命令实时可见、交互提示由用户本人应答
- 敏感输入（密码、MFA、sudo、gpg 口令）由用户键入，不经过 AI
- 可随时授予/收回管理员权限，关窗即终止命令而不结束会话
- 一台会话驱动最多四个远程控制台，本地默认命名管道通信

## 适用场景

- 让 AI 用 Az、AWS.Tools、kubectl、gh 等现有模块和 CLI 完成运维任务
- 与 AI 协作排查服务器网络安全隐患并按需修复
- 跨多台远程机器在同一会话中让 AI 执行命令

## 场景标签

 · 领域:开发者工具/AI 客户端基础设施

## 证据(README 行号)

> L13: *One MCP server that gives AI access to 10,000+ PowerShell modules and any CLI tool — in a console you can see, wit
> L102: - Claude Code, Claude Desktop, OpenCode, or any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "yotsuda/PowerShell.MCP 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 111 --> 125
    line [112, 113, 115, 116, 117, 119, 120, 121, 122, 123, 124, 123, 123]
```

2026-11-19 112 → 2026-12-18 123（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `596d7c528e6c` · [字段定义](../../DATASET.md)*
