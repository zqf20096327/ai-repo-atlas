# autopilot-foundry/autopilot

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/autopilot-foundry/autopilot) · 组织维护

**让编码 agent 夜间自动消化 backlog 的桌面编排器**

Electron 桌面应用，以循环方式驱动编码 agent CLI：每次迭代从 backlog 取一个任务、实现并运行用户自定义检查，通过则保留为提交，失败则回滚到 `…-failed-N` 分支并记录原因；backlog 耗尽时由 agent 根据项目目标生成后续任务。支持最多 6 个 agent 经 git worktree 并行、经合并队列逐个合并，提供 Telegram bot 与 CLI 两种遥控入口，界面含英文与俄文。使用前需自行安装并登录一个 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行（最多 6 个 slot，各占独立 git worktree），合并队列逐支合并
- 每次迭代运行自定义质量门（command/ratchet/progressive），失败有修复会话与回滚分支
- 订阅限额时由后备队列中的下一个 agent 接管，含花费上限与工作时间窗口
- Telegram bot 与 CLI 可查看状态、启停循环、下发任务与笔记

## 适用场景

- 睡前把项目 backlog 交给 agent 循环实现，早上审查提交与报告
- 多仓库项目并行推进多个任务并保持每个改动经过检查
- 通过 Telegram 在外出时干预正在运行的循环

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Autopilot runs an agent in a loop over your repositories. Each iteration takes one task from the backlog, implement
> L63: - Claude Code, Codex, OpenCode or your own CLI with `{model}`, `{effort}` and `{cwd}` placeholders. Custom CLIs are


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `18cf14db5ffd` · [字段定义](../../DATASET.md)*
