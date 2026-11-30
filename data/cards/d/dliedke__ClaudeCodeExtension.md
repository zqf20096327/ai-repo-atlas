# dliedke/ClaudeCodeExtension

⭐ 85 · C# · MIT · 推送 2026-11-25 · [GitHub](https://github.com/dliedke/ClaudeCodeExtension) · [官网](https://marketplace.visualstudio.com/items?itemName=dliedke.ClaudeCodeExtension) · 个人维护

**在 Visual Studio 内运行 Claude Code 等 AI 编码代理的扩展**

面向 Visual Studio 的扩展，把 Claude Code、Codex、Cursor Agent 等多个 AI 编码代理的 CLI 嵌入工具窗口运行：默认提供原生聊天文档页（格式化回答、彩色 diff、每轮耗时与费用），也支持内嵌终端模式；附带图片/文件粘贴、@ 文件选择、提示历史、会话恢复、代理结束后的自动动作（构建/测试/脚本）、GitHub Issues 自动修复与用量追踪。要求 VS 2022/2026 与 Windows 11，所选代理另有各自依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生聊天模式：回答排版、文件编辑彩色 diff、每轮耗时/费用显示
- 代理结束自动动作：提示音、通知、构建/测试/脚本，按解决方案配置
- GitHub Issues 工作流：每条 issue 在独立分支/worktree/聊天页修复并回帖
- Claude/Codex/Devin 会话历史管理与用量进度条

## 适用场景

- 在 Visual Studio 里不切窗口直接与 Claude Code/Codex 等代理对话
- 粘贴截图或拖入文件让代理分析
- 让代理自动修复构建错误和 GitHub issues
- 查看 diff 并按文件 Keep/Undo 审阅代理改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Native chat or terminal inside Visual Studio for the best AI coding agents on the market: **Claude Code, OpenAI Code
> L17: - **Embedded AI terminal** — Run any supported AI coding agent inside a Visual Studio tool window. Auto-detects the
> L83: ## Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "dliedke/ClaudeCodeExtension 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-28", "2026-11-30"]
    y-axis "stars" 76 --> 86
    line [78, 79, 77, 81, 82, 83, 84, 85, 85]
```

2026-10-28 78 → 2026-11-30 85（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e216523409f1` · [字段定义](../../DATASET.md)*
