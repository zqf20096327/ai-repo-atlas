# pqant/claude-continuity

⭐ 27 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/pqant/claude-continuity) · 个人维护

**为 Claude Code 提供零干预会话轮换与监督的 CLI 工具**

cc-continuity 监控 Claude Code 会话的上下文占比，越过阈值时自动完成会话轮换：生成经校验的结构化交接、以 refs/continuity/* 快照 git 树、清空上下文并注入续接提示，替代内置的 /compact 有损压缩。附带可选 watchdog 守护进程（模型服务器健康探测、冻结升级）、ntfy 手机通知、无人值守模式与 lanes 并行任务胶囊。要求 macOS 或 WSL，Python ≥ 3.11、tmux、curl，Claude Code ≥ 2.1.209。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 55%/62%/72% 阈值自动轮换会话并写结构化交接
- git 快照走 refs/continuity/* refs，不产生 commit/tag/branch
- 可选 watchdog 守护进程与 ntfy 生命周期通知
- needs-human 信号机制标记需人工介入的阻塞点

## 适用场景

- 让 agent 长时间跑完一个完整项目而不因上下文满而中断
- 无人值守运行时手机接收会话生命周期通知
- 模型服务器崩溃或冻结后恢复长任务运行

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Zero-touch session rotation and supervision for Claude Code.
> L24: cc-continuity watches the context ratio and, when it crosses a threshold, rotates the session with no user action:

## 星数曲线

```mermaid
xychart-beta
    title "pqant/claude-continuity 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-21 27 → 2026-12-20 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f2f15031b4e` · [字段定义](../../DATASET.md)*
