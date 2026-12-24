# pqant/claude-continuity

⭐ 27 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/pqant/claude-continuity) · 个人维护

**为 Claude Code 提供零干预会话轮换与监督的 CLI 工具**

cc-continuity 是围绕 Claude Code 的会话管理工具：监控上下文占比，达到阈值时自动轮换会话，用结构化且经验证的交接（handoff）替代有损的 /compact 摘要，并通过 refs/continuity/* 快照 git 树而不改动分支或提交。配套可选的 watchdog 守护进程（健康探测、冻结升级、自动重启）与 ntfy 手机推送，提供 needs-human 阻塞机制、无人值守模式（opt-in，跳过权限确认）与 lane 并行工作流。以 Python CLI 形式分发，运行时仅用标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按上下文阈值自动轮换会话，写入经 sha256 验证的结构化交接
- git 树经 refs/continuity/* 非侵入式快照，不触碰 commits/tags/branches
- 可选 watchdog 守护进程与 ntfy 生命周期推送（推送内容脱敏、仅限自配端点）
- lane 机制支持单仓库多工作流并行互不干扰

## 适用场景

- 让 agent 长时间端到端推进计划项目，不受上下文窗口填满影响
- 长会话中断（崩溃/睡眠/重启）后用 continue 恢复工作链
- 无人值守运行时通过 needs-human 信号在关键决策点接入人工

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Zero-touch session rotation and supervision for Claude Code.
> L24: cc-continuity watches the context ratio and, when it crosses a threshold, rotates the session with no user action:

## 星数曲线

```mermaid
xychart-beta
    title "pqant/claude-continuity 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-25 27 → 2026-12-24 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `328bd433145e` · [字段定义](../../DATASET.md)*
