# Kc1t/alethe-orchestrate-skill

⭐ 233 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Kc1t/alethe-orchestrate-skill) · 个人维护

**编排多个编码 CLI Agent 的技能：分派任务并报告开销**

以 Agent Skill 形式安装的编排层：由主 Agent 按剧本（playbook）把任务拆成多波 worker，分派给 Claude Code、Codex、Antigravity、Kimi 等 CLI Agent，在隔离 worktree 中读写并汇总结果。默认被动模式监视主会话花费与本地配额，把低价、有界的子任务交给 worker。运行结束后报告每个 worker 做了什么、花费多少。Python 3.9+ 可选，仅用标准库，hook 不联网。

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

- 11 种 playbook（cascade、scout-then-build、audit-at-scale 等）按任务形态分派
- worker 安全机制：禁用破坏性命令、checked worktree、checkout 前后比对
- 读取本地 transcript 与 session 文件估算 lead/worker token 与费用
- 支持通过 adapter 接入任意非交互 CLI（如 Kiro、Gemini CLI）

## 适用场景

- 让多个编码 Agent 分工完成重构并查看各 worker 的花费报告
- 在订阅配额内优先使用有余量的本地 CLI Agent
- 在大规模机械修改任务中把工作分派到低价模型

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Orchestrate coding agents, and prove it was worth it.
> L52:  You ask your agent to orchestrate a refactor. The lead agent picks a playbook, writes the briefs and dry-runs the 
> L48: 4. **Ask for the work**: `/alethe move the billing endpoints to v2`, or just ask in plain words while it is on. The

## 星数曲线

```mermaid
xychart-beta
    title "Kc1t/alethe-orchestrate-skill 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 207 --> 234
    line [209, 210, 211, 213, 214, 215, 216, 218, 220, 223, 227, 229, 232, 232]
```

2026-12-14 209 → 2027-01-02 232（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f5b618c55614` · [字段定义](../../DATASET.md)*
