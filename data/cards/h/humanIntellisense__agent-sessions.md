# humanIntellisense/agent-sessions

⭐ 4 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/humanIntellisense/agent-sessions) · 个人维护

**在 tmux 中运行并管理多个 Claude Code/Codex/shell 会话的终端应用**

基于 Rust 的键盘式 TUI 工具：在专用 tmux 服务器上运行一批 Claude Code、Codex CLI 或 shell 会话，提供统一会话列表（名称、目录、实时状态、上下文大小）。状态取自 Claude Code 自身 hooks 而非屏幕抓取；支持休眠时让各会话写交接笔记、唤醒后以空上下文读取笔记继续；重启后通过 systemd/crontab 自动恢复会话。针对手机 SSH 场景优化（45 列可读布局），安装脚本提供静态二进制，也可用 cargo 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个会话运行 Claude Code/Codex/shell，状态来自各工具自身 hooks
- sleep/wake 机制：交接笔记 + 空上下文唤醒
- 重启后自动恢复会话（systemd user service / LaunchAgent / crontab）
- 手机 SSH 布局适配（Termius/JuiceSSH，45 列可读）

## 适用场景

- 在服务器上同时运行多个编码 agent，SSH 从手机查看哪些需要人工介入
- 重启或长假前批量休眠 agent，回来后从交接笔记继续
- 统一管理分散在各 tmux 会话里的 Claude Code 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: `sessions` is a small terminal app that does that bookkeeping for you:
> L21: - **Attach in one key, detach with Ctrl+Q.** Each session is Claude Code in its own tmux session. Your own tmux set
> L191: - Sessions live on a **dedicated tmux server** (`tmux -L sessions`) with its own config, so your tmux, keys and th

## 星数曲线

```mermaid
xychart-beta
    title "humanIntellisense/agent-sessions 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f326d48df797` · [字段定义](../../DATASET.md)*
