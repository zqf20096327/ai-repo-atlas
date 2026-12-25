# dliedke/ClaudeCodeExtension

⭐ 90 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dliedke/ClaudeCodeExtension) · [官网](https://marketplace.visualstudio.com/items?itemName=dliedke.ClaudeCodeExtension) · 个人维护

**VS 扩展：在 Visual Studio 内操作多种 AI 编码 agent**

面向 Visual Studio 2022/2026 用户的扩展，把 Claude Code、Codex、Cursor Agent 等多个 AI 编码 agent 嵌入 IDE 运行。提供两种形态：原生聊天标签页（格式化回答、彩色 diff、耗时/费用统计）与嵌入式终端。关键机制包括图片/文件粘贴附加、编辑器选区发送、@文件选择器、自定义命令、agent 完工后自动动作（构建/测试/脚本）、Git 集成（commit message 生成、GitHub issue 自动修复）、用量跟踪与会话历史。仅支持 Windows 11，部分功能需原生模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生聊天模式：回答为格式化文本，文件编辑打开彩色 diff，附耗时与费用统计
- agent 完工自动动作：声音、通知、构建/测试/脚本，可自动发送构建错误与调试异常
- GitHub Issues 自动化：逐条 issue 在独立分支/worktree 修复并提交、合并、回复
- 20 种界面语言与 Claude/Codex/Devin 会话历史管理

## 适用场景

- 在 Visual Studio 里同时使用多个 AI 编码 agent 而不切换窗口
- 让 agent 自动修复构建错误和 GitHub issue
- 在 IDE 内查看 agent 的文件改动 diff 并逐文件保留/撤销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Native chat or terminal inside Visual Studio for the best AI coding agents on the market: **Claude Code, OpenAI Code
> L17: - **Embedded AI terminal** — Run any supported AI coding agent inside a Visual Studio tool window. Auto-detects the
> L85: ## Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "dliedke/ClaudeCodeExtension 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-25"]
    y-axis "stars" 83 --> 91
    line [84, 85, 84, 86, 89, 90, 90]
```

2026-11-26 84 → 2026-12-25 90（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `60be3138ae84` · [字段定义](../../DATASET.md)*
