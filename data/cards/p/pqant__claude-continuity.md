# pqant/claude-continuity

⭐ 27 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pqant/claude-continuity) · 个人维护

**为 Claude Code 提供零手动上下文轮换与会话监督的 CLI 工具**

围绕 Claude Code 构建的会话连续性工具：监控上下文占用比例，跨过阈值时自动轮换会话——让 agent 完成当前步骤、生成经校验的结构化交接文档、以 refs/continuity/* 快照 git 树（不产生 commit/tag/branch）、清空上下文并注入续接提示启动后继会话。可选 watchdog 守护进程监测模型服务器存活，可选 ntfy 推送生命周期事件到手机；另有无人值守模式与 per-repo 多工作流 lane 机制。要求 macOS 或 Windows WSL、Python ≥3.11、tmux、Claude Code ≥2.1.209。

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

- 零手动会话轮换：结构化交接替代有损压缩摘要
- git 树非侵入快照（refs/continuity/*），不动 commit/tag/branch
- 可选 watchdog 监测本地模型服务器（如 vLLM）冻结并自动恢复
- needs-human 信号：agent 遇阻时推送紧急通知并阻塞等待

## 适用场景

- 让 agent 长时间自主推进项目而不因上下文窗口耗尽中断
- 本地小窗口模型下保持长会话的决策与停止点不丢失
- 无人值守长时间运行时通过手机推送监控进度
- 在同一仓库并行运行多个互不干扰的工作流任务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Zero-touch session rotation and supervision for Claude Code.
> L20: **Why it exists.** Long sessions die when the context window fills up, and local LLMs make it worse: their window i
> L76: - Claude Code ≥ 2.1.209

## 星数曲线

```mermaid
xychart-beta
    title "pqant/claude-continuity 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `68961d0c2d0c` · [字段定义](../../DATASET.md)*
