# wilbeibi/catchup

⭐ 87 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**跨 AI 编码代理传递会话上下文并恢复工作的 CLI**

本地运行的命令行工具，读取 Claude Code、Codex、Cursor、Cline 等编码代理的本地会话记录，转为 Markdown 并支持用 fork 在同一或另一代理中恢复工作；提供关键词检索历史会话、按 ID 打开、读取压缩后上下文、配额用尽前提示等机制。免账号、无托管服务，MIT 许可；部分代理（如 Amp、Grok Bot）不能作为交互式启动目标。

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

- 跨代理会话交接：catchup fork --into 可在不同代理间迁移会话
- 关键词检索历史会话（--all-dirs -q）并按 ID 打开
- 读取本地会话为干净 Markdown，支持 --agent 详细形式含失败工具调用
- 配额可见性：状态栏显示与用尽前提醒

## 适用场景

- Claude Code 用量达到限制后把会话交给 Codex 继续
- 任务中途换用另一个编码代理而不重新描述需求
- 按关键词找回并恢复较早的工作会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Coding agents pass a session transcript through a handoff machine
> L7: `catchup` is a local-first CLI for cross-agent session handoff: move a coding session from Claude Code to Codex, Cur
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Antigravity**, **OpenCode**, **Pi 

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-26", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 78 --> 88
    line [79, 83, 84, 85, 86, 87, 87]
```

2026-11-07 79 → 2026-12-07 87（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5855c41b657b` · [字段定义](../../DATASET.md)*
