# dliedke/ClaudeCodeExtension

⭐ 90 · C# · MIT · 推送 2026-12-15 · [GitHub](https://github.com/dliedke/ClaudeCodeExtension) · [官网](https://marketplace.visualstudio.com/items?itemName=dliedke.ClaudeCodeExtension) · 个人维护

**在 Visual Studio 内托管多种 AI 编码 Agent 的扩展界面**

面向 Visual Studio 的扩展，在 IDE 内以原生聊天或嵌入终端方式运行 Claude Code、OpenAI Codex、Cursor Agent、Devin 等 10 个 AI 编码 Agent。提供图片/文件粘贴、集成 diff 查看器、Agent 完成后自动动作、用量跟踪、会话历史、GitHub Issues 自动修复等。要求 VS 2022/2026 与 Windows 11；Agent 本身需另行安装并持有相应订阅或账号。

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

- 原生聊天模式：格式化回答、彩色 diff、耗时与费用统计、可中途切换 agent/模型/权限
- 集成 diff 查看器与每文件 Keep/Undo 审查，支持 git pull 前置与构建错误自动回传
- On Agent Finish 自动动作、GitHub Issues 分支化自动修复、生成提交信息
- 20 种界面语言与主题自适应，设置持久化到本地 JSON

## 适用场景

- 在 Visual Studio 里用聊天界面代替终端操作 Claude Code/Codex 等 Agent
- 让 Agent 在独立分支中逐个修复 GitHub Issues
- 自动把构建错误和未处理异常回传给 Agent 修复
- 跟踪 Claude 用量并管理历史会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Native chat or terminal inside Visual Studio for the best AI coding agents on the market: **Claude Code, OpenAI Code
> L17: - **Embedded AI terminal** — Run any supported AI coding agent inside a Visual Studio tool window. Auto-detects the
> L85: By default only **Claude Code** is shown in the agent picker — use *⚙ → Configure Visible Code Agents...* to opt in

## 星数曲线

```mermaid
xychart-beta
    title "dliedke/ClaudeCodeExtension 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 82 --> 91
    line [83, 84, 85, 84, 86, 89, 90, 90]
```

2026-11-18 83 → 2026-12-17 90（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `80478bdadc12` · [字段定义](../../DATASET.md)*
