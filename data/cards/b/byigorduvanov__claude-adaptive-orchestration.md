# byigorduvanov/claude-adaptive-orchestration

⭐ 20 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/byigorduvanov/claude-adaptive-orchestration) · 个人维护 · 中文 README

**为 Claude Code 提供实测打磨的规则、hooks 与 agent 编排配置**

一套针对 Claude Code 的配置仓库，源自真实交易系统开发工作：包含规则文件（CLAUDE.md）、16 个纯 Python 实现且不调用模型的 hooks（含 force-push/delete/ask/plan 四类守卫）、4 个只读 agent（scout/reviewer/critical-reviewer/verifier，分别指定 haiku/sonnet/opus 模型）、基于真实事故构建的 reviewer 评测集、每周自我改进循环，以及在自己的任务上做盲测 A/B 的 benchmark 套件。安装脚本将文件装入 ~/.claude 并接线 settings.json，支持备份、合并与重复运行。设计原则是不设固定 pipeline，由模型按任务自行选择形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个纯 Python hooks，不做模型调用，附 676 个测试用例
- 4 个只读 agent 按任务风险指定 haiku/sonnet/opus
- 可移动资金的 diff 触发双模型盲审
- 盲测 A/B 工具与公开的失败结果（rework 率未降等）

## 适用场景

- 为个人或团队的 Claude Code 会话配置任务守卫与评审流程
- 在涉资金路径的代码变更中启用双模型盲审
- 在自己的任务集上对两种 Claude Code 配置做盲测对比

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: **A battle-tested Claude Code setup from real trading-system work:** rules, 12 hooks, 4 lean agents,
> L98: Every task message goes through one loop, assembled from Anthropic's own guidance (docs/anthropic-workflow.md):
> L131: |`hooks/`|16 hooks: task contract, 4 guards, the main-mind board hooks, resource ledger, memory health, reply lang

## 星数曲线

```mermaid
xychart-beta
    title "byigorduvanov/claude-adaptive-orchestration 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-16 20 → 2026-12-18 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7c8154db0330` · [字段定义](../../DATASET.md)*
