# aliengiraffe/vigilante

⭐ 43 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/aliengiraffe/vigilante) · 个人维护

**为编码 agent 提供沙箱化 issue-to-PR 编排的本地控制面**

以 git worktree 为隔离单位、把 GitHub issue 转为受控 PR 流水线的编排层：每个 issue 独立分支与 worktree、凭证作用域收紧、进度经 issue 评论与会话状态回写、提供 resume/redispatch/cleanup 恢复流程，并监控 GitHub API 配额。本身不是模型，而是调度并启动受支持的编码 agent CLI（claude 默认、codex/gemini/opencode 可选）。面向希望在仓库侧约束 agent 行为、留存审计轨迹的开发者与仓库维护者。安装走 Homebrew 或 PyPI（预编译二进制），依赖 git、gh 与本地 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 issue 独立 git worktree 隔离，主检出不受影响
- provider-neutral：支持 claude（默认）、codex、gemini、opencode 等无头编码 agent CLI
- resume/redispatch/cleanup 为一等恢复流程，含 GitHub API 速率感知
- issue 标签路由模型（如 claude:opus、codex:sol）

## 适用场景

- 让编码 agent 自动认领 GitHub issue 并提交 PR，同时保持主分支安全
- 需要完整审计轨迹与受控生命周期管理时运行多个 agent 任务
- 对 agent 执行做仓库级隔离与凭证收紧
- 对 Node.js 仓库运行确定性的包加固扫描

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: `vigilante` is a sandbox-first orchestration layer for coding agents.
> L15: It is not the model itself. Vigilante schedules work, prepares isolated worktrees, launches a supported coding-agen
> L48: - **Provider-neutral orchestration.** Works with supported headless coding-agent CLIs including `codex`, `claude`, 

## 星数曲线

```mermaid
xychart-beta
    title "aliengiraffe/vigilante 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-23", "2026-12-04", "2026-12-10"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-11 41 → 2026-12-10 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `404b58858bce` · [字段定义](../../DATASET.md)*
