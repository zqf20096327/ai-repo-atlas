# wilbeibi/catchup

⭐ 95 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**本地 CLI：在多个编码 Agent 间交接并恢复会话上下文**

catchup 是一个 local-first 的命令行工具，将编码 Agent（如 Claude Code、Codex、Cursor、Cline 等）的本地会话读取为 Markdown，并通过 fork 命令在同一或不同 Agent 中恢复工作，避免重新描述任务背景。支持按关键词跨项目、跨 Agent 搜索历史会话，可读取 IDE 桌面数据库与 Devin 网页会话（经 API key）。MIT 许可、无账号、无托管服务；以 Homebrew 与 Windows 二进制分发。限制包括单 Agent 操作、不合并历史、部分 Agent 无法作为 --into 目标启动。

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

- 跨 Agent 会话交接：catchup fork --into 将会话种子到另一 Agent
- 按关键词跨项目、跨 Agent 搜索并列出会话及 fork 关系
- 读取 Cursor IDE 桌面库与 Devin 网页会话（v3beta1 端点）
- Homebrew 与 Windows 二进制分发，MIT 许可，无托管服务

## 适用场景

- Claude Code 达到用量上限后把会话交接给 Codex 继续
- 中途换工具时恢复之前的任务上下文
- 按关键词找回并重新打开旧的编码会话
- 为发生过 compaction 的会话读取裁剪后的上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `catchup` is a local-first CLI for cross-agent session handoff: move a coding session from Claude Code to Codex, Cur
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Antigravity**, **OpenCode**, **Pi 
> L44: ## Usage

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 84 --> 96
    line [85, 86, 87, 88, 92, 93, 95]
```

2026-12-01 85 → 2026-12-30 95（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `318d241ff4ad` · [字段定义](../../DATASET.md)*
