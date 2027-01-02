# Giamme/forge

⭐ 17 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Giamme/forge) · [官网](https://giamme.github.io/forge/) · 个人维护

**多模型编码编排工具：一个模型实现、另一个模型审查真实 diff**

forge 是一个可装进多种 agent CLI 的技能与命令行工具：接收编码目标后，由实现者模型（dwarf）在隔离的 git worktree 中完成编码，qa 审查者读取真实 diff 而非实现者的自我总结，未通过的任务保留分支带审查意见重试，仅通过的任务经 integrate --approved 合入。支持 --decompose-level 将目标拆分为任务、按难度路由到不同模型并行执行，附带 forge-ui 三维可视化面板与可选 dashboard 桌面应用。要求 bash、git、Python 3.9+ 及被路由的 agent CLI。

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

- qa 审查者读取真实 diff，而非实现模型的自我总结
- --decompose-level 拆分任务并按难度路由模型，在隔离 git worktree 中并行运行
- 支持通过 codex/claude/openclaude/opencode/antigravity/grok 六种 agent CLI 运行任一模型
- forge-ui 本地页面实时绘制运行过程，含模型排行榜与文件热力图

## 适用场景

- 让一个模型写代码、另一个模型独立审查后再合并
- 把大型编码目标拆成任务并行派给不同模型
- 无人值守运行时保留人工签核/部署等步骤的等待点

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A skill for Claude Code, Codex, OpenCode, OpenClaude, Antigravity and Grok, with an app of its own.
> L25: You hand forge a coding goal and pick the models. **Dwarves** implement it. A **qa** reviewer
> L82: git, Python 3.9 or later, and the agent CLIs you route models through;

## 星数曲线

```mermaid
xychart-beta
    title "Giamme/forge 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 18
    line [10, 14, 17, 17]
```

2026-12-30 10 → 2027-01-02 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `90fa131d7ca7` · [字段定义](../../DATASET.md)*
