# dliedke/ClaudeCodeExtension

⭐ 90 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dliedke/ClaudeCodeExtension) · [官网](https://marketplace.visualstudio.com/items?itemName=dliedke.ClaudeCodeExtension) · 个人维护

**给 VS 开发者的 AI 编码 agent 集成扩展**

面向 Visual Studio 2022/2026（Windows）的 .NET 扩展，把多种 AI 编码 agent（Claude Code、Codex、Cursor Agent、Open Code、Devin、PI、Google Antigravity、Reasonix、Qwen Code、Grok）以原生聊天或内嵌终端形式集成进 IDE。提供图片/文件粘贴与附件、集成 diff 查看器、agent 完工后自动动作、用量跟踪与会话历史、GitHub Issues 自动修复流程、20 种界面语言。安装方式为 VSIX（VS 内 Manage Extensions 或下载），系统要求 Windows 11，还需所选 agent 自身的依赖。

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

- 原生聊天模式：格式化回答、文件编辑彩色 diff、耗时与费用显示
- Agent 完工自动动作：声音、通知、构建/测试/脚本执行
- GitHub Issues 列表并逐条在独立分支修复、提交与回复
- 20 种界面语言与自定义命令/提示历史

## 适用场景

- 在 Visual Studio 内不切窗口直接使用 Claude Code 等 agent
- 通过集成 diff 视图逐文件审查 agent 的代码改动
- 让 agent 自动修复 GitHub Issues 并提交合并
- 自动把构建错误与调试异常发送给 agent 修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Native chat or terminal inside Visual Studio for the best AI coding agents on the market: **Claude Code, OpenAI Code
> L17: - **Embedded AI terminal** — Run any supported AI coding agent inside a Visual Studio tool window. Auto-detects the
> L83: ## Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "dliedke/ClaudeCodeExtension 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 83 --> 91
    line [84, 85, 84, 86, 89, 90, 90]
```

2026-11-21 84 → 2026-12-20 90（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3a2ebc208d21` · [字段定义](../../DATASET.md)*
