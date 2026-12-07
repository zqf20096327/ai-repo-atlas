# dliedke/ClaudeCodeExtension

⭐ 84 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dliedke/ClaudeCodeExtension) · [官网](https://marketplace.visualstudio.com/items?itemName=dliedke.ClaudeCodeExtension) · 个人维护 · 中文 README

**Visual Studio 扩展：为 AI 编码代理提供统一界面**

在 Visual Studio 内以原生聊天标签页或内嵌终端方式运行多个 AI 编码代理（Claude Code、Codex、Cursor Agent、Devin 等 10 个），提供图片/文件粘贴、差异查看器、代理完成后的自动动作、用量跟踪与会话历史。默认仅显示 Claude Code，其余代理需手动开启。要求 VS 2022/2026 与 Windows 11，各代理另有自身订阅或依赖要求。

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

- 支持 10 个 AI 编码代理，默认接入 Claude Code 并显示用量进度条
- 原生聊天模式：文件编辑以彩色 diff 展示，支持并行聊天与会话恢复
- 代理结束后可自动运行构建/测试/脚本，可自动发送构建错误与异常堆栈
- GitHub Issues 自动修复流程：逐 issue 开分支、提交、合并并回复

## 适用场景

- 在 Visual Studio 里不切窗口地使用 Claude Code/Codex 等代理写代码
- 让代理自动修复 GitHub issues 并逐个提交
- 跟踪 Claude 用量与会话成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Native chat or terminal inside Visual Studio for the best AI coding agents on the market: **Claude Code, OpenAI Code
> L83: ## Supported AI Providers
> L102: ## System Requirements

## 星数曲线

```mermaid
xychart-beta
    title "dliedke/ClaudeCodeExtension 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-28", "2026-12-05", "2026-12-07"]
    y-axis "stars" 76 --> 86
    line [77, 81, 82, 83, 84, 85, 84, 84]
```

2026-11-07 77 → 2026-12-07 84（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `df5357a877b0` · [字段定义](../../DATASET.md)*
