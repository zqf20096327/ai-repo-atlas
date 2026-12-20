# termilly/termilly

⭐ 72 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/termilly/termilly) · [官网](https://termilly.com) · 个人维护

**跨平台终端管理器：在同一工作区运行与协调 AI 编码代理**

面向 Windows/macOS/Linux 的终端与 AI 代理管理器，将按项目分组的工作区、多 shell（PowerShell、WSL、SSH 等）、标签与分屏布局整合为一体；支持会话重启恢复、加密持久化与后台保活。针对编码代理提供侧边栏状态显示（Claude Code/Codex 的工作/等待/完成）、代理输出视图、文件改动 diff 预览、任务清单与定时代理提示词；并提供 termilly 命令与 MCP server 供脚本和代理调用终端。提供三平台安装包，也可从源码构建（需 .NET 10 SDK 与 Node.js 24）。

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

- Claude Code 与 Codex 状态在侧边栏/标题栏显示，并附通知
- 代理编辑的每个文件的 diff 变更预览
- termilly 命令与 MCP server 使脚本和代理可操作终端
- 工作区会话恢复，关闭窗口可不终止 shell

## 适用场景

- 在同一界面并行管理多个编码代理与 shell 会话
- 代理改代码时实时查看文件 diff 并在完成后人工复核
- 通过手机或另一台电脑远程访问工作区与代理
- 定时执行命令与代理提示词并接收报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: Termilly brings terminals and AI agents together in a unified workspace where you can run, search, manage, and coord
> L29: - **Coding agents in view.** Claude Code's and Codex's state (working, waiting for you, done) shows in the sidebar 
> L37: - **Every shell.** PowerShell, cmd, Git Bash, WSL, SSH (with your `~/.ssh/config`), serial ports and network consol

## 星数曲线

```mermaid
xychart-beta
    title "termilly/termilly 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-20"]
    y-axis "stars" 49 --> 74
    line [51, 55, 61, 62, 66, 68, 69, 70, 71, 72, 72]
```

2026-11-21 51 → 2026-12-20 72（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5447d4c07e57` · [字段定义](../../DATASET.md)*
