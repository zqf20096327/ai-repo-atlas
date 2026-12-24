# nairiai/nairid

⭐ 26 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nairiai/nairid) · [官网](https://nairi.ai) · 组织维护

**把 AI 编码助手接入 Slack/Discord 协作的守护进程**

nairid 是连接 AI 编码助手与团队协作平台的守护进程：在本机运行 Claude Code、Cursor、Codex、OpenCode 等 CLI agent，使其可由 Slack/Discord 触发，自主创建分支、修改代码并生成 PR。要求 Go 1.24 或 Homebrew 安装，运行依赖 Git、GitHub CLI 与 Nairi API key。支持会话超时、日志留存清理、优雅关停等配置，并区分安全模式（编辑需审批）与旁路权限模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 4 种 AI 编码助手（Claude Code 默认）并可指定模型
- 连接 Slack/Discord，触发 agent 自主建分支、提 PR
- 提供 acceptEdits 与 bypassPermissions 两种权限模式及安全建议
- 支持会话超时控制、日志轮转/清理与优雅关停配置

## 适用场景

- 让团队成员在 Slack 中指派 AI agent 处理代码任务
- 通过 Discord 远程驱动编码 agent 并自动产出 PR
- 为团队用专用 bot 账号管理 AI 提交的代码变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: The Nairi daemon - runs your AI coding agents and connects them to the Nairi platform. nairid bridges AI assistants 
> L7: - **Claude Code**: Anthropic's official CLI tool for software engineering (default)
> L51: **Important**: nairid will autonomously create branches, make changes, and create pull requests. To avoid conflicts

## 星数曲线

```mermaid
xychart-beta
    title "nairiai/nairid 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-24 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ece7c7362026` · [字段定义](../../DATASET.md)*
