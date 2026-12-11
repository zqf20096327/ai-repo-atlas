# yotsuda/PowerShell.MCP

⭐ 123 · C# · MIT · 推送 2026-12-08 · [GitHub](https://github.com/yotsuda/PowerShell.MCP) · [官网](https://www.powershellgallery.com/packages/PowerShell.MCP) · 个人维护

**让 Claude Code 等 MCP 客户端在可见控制台运行 PowerShell 与 CLI 工具**

一个 MCP 服务器模块：AI 客户端通过它在本机打开 PowerShell 控制台并执行命令与 CLI 工具，用户在桌面窗口实时观看每条命令、亲自输入密码/MFA/口令、关闭窗口即中断命令而会话不终止。提供 11 个 MCP 工具（本机控制台与最多四个远程控制台的启动、执行、取消、断开），支持随时授予/回收管理员权限，通过命名管道本地运行、仅远程控制时开 TCP 端口。需 PowerShell 7.4+，经 PowerShell Gallery 安装。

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

- 共享控制台：实时查看命令、亲自输入机密信息、关窗即停
- 11 个 MCP 工具，支持本机与最多 4 台远程机器的并行控制台
- 随时授予/回收管理员权限，会话可不中断切换
- 默认命名管道本地通信，附powershell-mcp-security 安全审计插件

## 适用场景

- 让 Claude Code 代为执行 Azure/云资源管理等 PowerShell 运维任务
- AI 协助对本机或远程服务器做只读优先的网络安全审计
- 在可监督的环境下让 AI 组合 gh/git/docker 等命令构建流水线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: *One MCP server that gives AI access to 10,000+ PowerShell modules and any CLI tool — in a console you can see, wit
> L102: - Claude Code, Claude Desktop, OpenCode, or any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "yotsuda/PowerShell.MCP 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 109 --> 124
    line [110, 111, 112, 113, 115, 116, 117, 119, 120, 121, 122, 123, 123]
```

2026-11-12 110 → 2026-12-11 123（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8eeaff31b413` · [字段定义](../../DATASET.md)*
