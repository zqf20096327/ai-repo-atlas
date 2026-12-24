# dallay/agentsync

⭐ 93 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dallay/agentsync) · [官网](https://dallay.github.io/agentsync/) · 个人维护

**为多 AI 编码助手统一同步 agent 配置的 CLI 工具**

AgentSync 是一个用符号链接同步 AI 编码助手配置的便携 CLI。它把 `.agents/` 目录作为单一配置源，向 Claude Code、GitHub Copilot、Gemini CLI、Cursor 等 15 种工具创建符号链接，覆盖 instructions、commands、agents、skills、MCP 服务器等条目；支持 `init`、`apply`、`status` 等命令，同步时不修改用户级全局配置，并在合并 MCP 配置时保留未被管理的服务器。面向在多个 AI 编码工具间维护一致配置的开发者。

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

- 以符号链接（非复制）同步，配置变更即时传播
- 覆盖 15 种 AI 编码助手的配置路径差异
- MCP 配置合并时保留未管理的服务器与无关设置
- 不写入用户级全局配置（如 ~/.claude/）

## 适用场景

- 团队内为多种 AI 编码工具维护统一的 instructions 与 agents 配置
- 迁移现有配置到 `.agents/` 单一来源
- 在不同项目工具组合下复用同一套 skills 与 MCP 服务器配置

## 场景标签

 · 领域:开发工具/配置管理

## 证据(README 行号)

> L22: A fast, portable CLI tool for synchronizing AI agent configurations and MCP servers across multiple
> L66: AgentSync maintains a **single source of truth** in `.agents/` and creates symlinks where an agent
> L211: ## Features

## 星数曲线

```mermaid
xychart-beta
    title "dallay/agentsync 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 77 --> 94
    line [78, 79, 80, 81, 83, 84, 85, 86, 88, 89, 91, 92, 93, 93]
```

2026-11-25 78 → 2026-12-24 93（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b81456fa12c5` · [字段定义](../../DATASET.md)*
