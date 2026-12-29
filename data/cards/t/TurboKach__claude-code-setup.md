# TurboKach/claude-code-setup

⭐ 15 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/TurboKach/claude-code-setup) · 个人维护

**为 Claude Code 用户提供多智能体并行开发工作流配置套件**

一套 Claude Code 配置仓库：包含 CLAUDE.md 原则层、按路径加载的用户规则、六阶段 feature-workflow 技能（plan→执行→评审→合并→codex 交叉复核）、以及 9 个钉选模型与 effort 等级的角色 agent（explorer/plan-reviewer/team-executor/fixer/codex-triage 等）。通过 install.sh 一键复制到 ~/.claude 并合并 settings 键，附带 stack-update 自更新机制与更新检查 hook。适用于使用 Claude Code 进行功能开发并需要并行 subagent 协作的开发者。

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

- 六阶段单主控 feature 流水线，并行 fan-out 到后台 subagent（worktree 隔离写入后合并）
- 9 个角色 agent 钉选模型与 effort 等级（Opus 规划评审、Sonnet 执行）
- codex exec 交叉复核门，codex-challenge.sh 按 base..head 范围对抗审查并输出去重裁决
- install.sh 一键安装（含备份与 settings 合并）及 stack-update 自更新流程

## 适用场景

- 为多个独立子任务并行派发 subagent 执行功能开发
- 在合并前用 codex 做对抗式代码复核
- 按角色固定模型与 effort 控制多 agent 的 token 消耗

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: My Claude Code setup: an opinionated `CLAUDE.md`, plus
> L47: Only the **lead** (your main session) spawns. Every step delegates to a subagent

## 星数曲线

```mermaid
xychart-beta
    title "TurboKach/claude-code-setup 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 13, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `63372b592a3f` · [字段定义](../../DATASET.md)*
