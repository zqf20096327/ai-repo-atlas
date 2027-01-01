# dliedke/ClaudeCodeExtension

⭐ 90 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dliedke/ClaudeCodeExtension) · [官网](https://marketplace.visualstudio.com/items?itemName=dliedke.ClaudeCodeExtension) · 个人维护

**在 Visual Studio 内运行多种 AI 编码 agent 的扩展**

Visual Studio 扩展，在 IDE 内以原生聊天或嵌入式终端方式运行多种 AI 编码 agent（Claude Code、Codex、Cursor Agent、Devin 等 10 种）。提供图片/文件粘贴、集成 diff 查看器、agent 结束后的自动动作、会话历史、用量进度条、自定义命令、GitHub issue 自动修复等机制。要求 Visual Studio 2022/2026、Windows 11，各 agent 另有其账号与依赖要求。通过 VSIX 或 VS 扩展市场安装。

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

- 原生聊天模式：格式化回答、彩色 diff、每轮耗时/费用统计
- On Agent Finish 自动动作：构建、运行测试、脚本或后续命令
- Claude/Codex/Devin 会话历史管理与恢复（Windows 和 WSL）
- 支持 20 种界面语言，含简繁中文

## 适用场景

- 在 Visual Studio 内统一使用多个 AI 编码 agent，不必切换终端
- 自动把构建错误或未处理异常发送给 agent 修复
- 为当前改动生成 commit message 并一键提交推送
- 按 GitHub issue 自动开分支修复并回复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Native chat or terminal inside Visual Studio for the best AI coding agents on the market: **Claude Code, OpenAI Code
> L17: - **Embedded AI terminal** — Run any supported AI coding agent inside a Visual Studio tool window. Auto-detects the
> L87: ## Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "dliedke/ClaudeCodeExtension 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2027-01-01"]
    y-axis "stars" 83 --> 91
    line [85, 84, 86, 89, 90, 90]
```

2026-12-03 85 → 2027-01-01 90（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `61be96ce05ee` · [字段定义](../../DATASET.md)*
