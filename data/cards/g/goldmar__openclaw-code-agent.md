# goldmar/openclaw-code-agent

⭐ 50 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/goldmar/openclaw-code-agent) · [官网](https://www.npmjs.com/package/openclaw-code-agent) · 个人维护

**OpenClaw 聊天中的编码 agent 编排插件：审批计划到合并 PR**

OpenClaw 的有状态编码 agent 插件，将 Claude Code、Codex、OpenCode 作为受管后台会话运行，补足裸 agent CLI 缺少的能力：计划审批、会话生命周期管理（挂起/恢复/fork/中断/跨 Gateway 重启恢复）、唤醒路由、隔离 git worktree、合并与 PR 后续处理、显式目标循环。默认审查优先策略，支持 Telegram/Discord 按钮交互决策（Merge/Open PR/Later/Discard），会话输出与成本（USD、per-model、用量窗口）可观测。需 OpenClaw 2026.10.1 与 Node 特定版本，Codex 会话需 Codex CLI 0.156.1+。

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

- 计划→审批→执行的默认审查优先循环，三个 harness 共用同一审批 UX
- 委托式 worktree 隔离与分支后续处理策略（ask/manual/auto-merge/auto-pr 等）
- 完整会话生命周期：挂起、恢复、fork、中断、跨 Gateway 重启恢复
- agent_sessions/agent_output/agent_stats 显示状态、输出、时长与 USD 成本

## 适用场景

- 从 Telegram/Discord 发起编码任务并按按钮审批计划
- 在隔离 worktree 中让 agent 改代码后一键合并或开 PR
- 监控多个编码 agent 会话的成本与运行状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `openclaw-code-agent` (OCA) turns your OpenClaw chat into a control room for real coding agents. Claude Code, Codex,
> L21: - **Multiple harnesses, one control plane**. Claude Code, Codex, and OpenCode share the same tools, routing, notifi
> L140: OCA 6.0.9 targets the OpenClaw `2026.10.1` package and public SDK and requires `2026.10.1` for installation and lo

## 星数曲线

```mermaid
xychart-beta
    title "goldmar/openclaw-code-agent 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-20 49 → 2026-12-19 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c87b22d5eba0` · [字段定义](../../DATASET.md)*
