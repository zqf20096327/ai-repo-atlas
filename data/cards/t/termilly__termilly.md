# termilly/termilly

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/termilly/termilly) · [官网](https://termilly.com) · 个人维护

**给开发者的跨平台终端：把终端与编码 agent 纳入同一窗口管理**

面向 Windows、macOS 和 Linux 的终端应用，将终端按项目分组为工作区，重启后恢复终端及其输出。围绕编码 agent 提供状态显示（等待/工作/完成）、每步视图、文件变更 diff 预览、任务列表与定时 agent 提示词；同时提供 Git 窗口、全局搜索、SSH、串口、代码片段与 prod 标签防护等功能。提供各平台安装包，也可用 .NET 10 SDK 与 Node.js 24 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区管理终端，重启后恢复滚动缓冲区，磁盘加密存储
- 显示 Claude Code 与 Codex 的状态，模型、用量、费用与 git 分支状态栏
- agent 编辑文件的变更 diff 预览与任务列表（一个 agent 实现、另一个复核）
- 提供 termilly 命令与 MCP server，供脚本和 agent 调用终端、任务、定时与 Notepad

## 适用场景

- 在同一窗口管理多个项目的终端与 shell
- 跟踪编码 agent 的工作状态并在其需要时收到通知
- 从手机或其他电脑远程访问工作区与 agent
- 通过任务列表让 agent 实现代码并由另一 agent 复核

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L4: Termilly groups your terminals into workspaces, brings them back after a restart with their output, and shows you wh
> L29: - **Coding agents in view.** Claude Code's and Codex's state (working, waiting for you, done) shows in the sidebar 
> L37: - **Every shell.** PowerShell, cmd, Git Bash, WSL, SSH (with your `~/.ssh/config`), serial ports and network consol

## 星数曲线

```mermaid
xychart-beta
    title "termilly/termilly 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 21 --> 73
    line [25, 27, 28, 29, 30, 31, 45, 51, 55, 61, 62, 66, 68, 69, 69]
```

2026-11-08 25 → 2026-12-01 69（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd0e8bd1151a` · [字段定义](../../DATASET.md)*
