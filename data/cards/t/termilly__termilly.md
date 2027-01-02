# termilly/termilly

⭐ 88 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/termilly/termilly) · [官网](https://termilly.com) · 个人维护

**给开发者的终端工作区：统一运行和管理 shell 与 AI 编码代理**

跨平台桌面终端管理器，把终端与 AI 代理放入同一工作区：终端按项目分组为工作区（标签、分栏、重启后保留滚动回溯），支持 PowerShell、cmd、Git Bash、WSL、SSH、串口等；代理方面在侧边栏显示 Claude Code、Codex、GitHub Copilot、OpenCode 的状态并在需要时通知，支持就地回答代理提问、团队协作运行、每代理独立 git worktree。另含 Git 图形窗口、全局搜索历史输出、To do/Notepad、`termilly` 命令与 MCP server。提供 Windows/macOS/deb 安装包，也可从源码构建（.NET 10 SDK + Node.js 24）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侧边栏显示各代理状态并在需要人工时通知
- 团队运行与 worker 分工，每个代理独立 git worktree
- 统一搜索终端、命令历史与输出（含已关闭终端）
- 提供 `termilly` 命令与 MCP server 供脚本和代理调用终端

## 适用场景

- 在多个项目工作区中并行运行多个编码代理并统一查看状态
- 通过手机或另一台电脑远程访问工作区里的终端和代理
- 把仓库中的 GitHub issue 指派给代理处理
- 用图形界面查看 Git 历史并解决合并冲突

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: Termilly brings terminals and AI agents together in a unified workspace where you can run, search, manage, and coord
> L36: - **See which agent needs you.** Claude Code, Codex, GitHub Copilot and OpenCode show their state in the sidebar, w
> L55: - **Scriptable.** A `termilly` command and an MCP server, so scripts and agents can use your terminals.

## 星数曲线

```mermaid
xychart-beta
    title "termilly/termilly 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 68 --> 89
    line [69, 70, 71, 72, 73, 76, 81, 83, 84, 85, 86, 88, 88]
```

2026-12-04 69 → 2027-01-02 88（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `efe1ccd39124` · [字段定义](../../DATASET.md)*
