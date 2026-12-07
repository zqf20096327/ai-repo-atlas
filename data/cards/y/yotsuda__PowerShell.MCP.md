# yotsuda/PowerShell.MCP

⭐ 122 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yotsuda/PowerShell.MCP) · [官网](https://www.powershellgallery.com/packages/PowerShell.MCP) · 个人维护

**让 Claude Code 等 MCP 客户端通过共享 PowerShell 控制台操作系统**

一个 MCP 服务器，使 Claude Code、Claude Desktop 等兼容客户端能在用户可见的桌面 PowerShell 控制台中执行命令：用户实时查看每条命令、亲自回答交互提示并输入密码/密钥，关闭窗口即可终止命令而不中断会话。AI 通过 Get-Help 学习并调用 PowerShell Gallery 的 10,000+ 模块（Az、AWS.Tools、Microsoft.Graph 等）与任意 CLI（git、docker、kubectl、gh 等）；支持持久会话、并行多控制台、最多四台远程机器的远程控制、随时授予/收回管理员权限，以及配套的 powershell-mcp-security 安全审计插件。默认仅用命名管道本地通信，远程控制时临时开 TCP 端口。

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

- 共享控制台：用户实时查看命令、亲自输入密码/MFA/sudo 等密钥
- 持久会话：认证一次，模块/变量/函数保持加载
- 支持驱动最多四台远程机器的控制台（配对码连接）
- 配套 powershell-mcp-security 插件做网络只读审计与加固

## 适用场景

- 让 AI 在 Azure/AWS 等云环境中执行运维命令，全程可见可控
- 用 AI 审计并加固本机或远程服务器的网络安全配置
- 由 AI 构建跨服务 PowerShell 管道处理日常管理任务

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: *One MCP server that gives AI access to 10,000+ PowerShell modules and any CLI tool — in a console you can see, wit
> L25: - **One server replaces many** — PowerShell Gallery modules (Az, AWS.Tools, Microsoft.Graph, …) and any CLI (git, d
> L102: - Claude Code, Claude Desktop, or any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "yotsuda/PowerShell.MCP 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 106 --> 123
    line [107, 110, 111, 112, 113, 115, 116, 117, 119, 120, 121, 122]
```

2026-11-07 107 → 2026-12-07 122（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6cf0d1c4ce4b` · [字段定义](../../DATASET.md)*
